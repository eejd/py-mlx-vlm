# Work carried on `local` that is not in Neywa-Labs/mlx-vlm (formerly Blaizzy/mlx-vlm)

`local` = upstream release tag + the commits below. `main` mirrors the upstream `main` (Neywa-Labs/mlx-vlm)
(fast-forward only; reset once on 2026-10-16, old tip tagged `archive/main-pre-sync-b39e1df`).

| What | Branch | Upstream status |
|---|---|---|
| Serve tekken checkpoints (Devstral-Small-2, Ministral-3): processor kwargs, detokenizer fallback, tokenizer.json control tokens, parallel tool calls | `topic/tekken-devstral-server` (on `main`); on `local` it is applied to v0.7.4 | not submitted; still needed on v0.7.8 and `main` |
| Do not add a second BOS to chat prompts whose template already emits it (Llama 3: 238/195/91 instead of 237/194/90 prompt tokens): server `_cpu_preprocess`, `generate`/`stream_generate` and batch generation | `topic/chat-template-no-double-bos` (based on `local`; the same call sites are unchanged on upstream `main`, read not run) | not submitted; nothing is posted upstream before the quantbench + agentbench soak (ADR-0008); eejd/py-mlx-vlm#2 |
| MiniCPM5 tool parser: a parameter value holding `<` or `&` without CDATA no longer makes the call invalid (it was parsed with `xml.etree`; 4 of 20 `tool_arg` cases of MiniCPM5-2B-4bit came back as plain text, no `tool_calls`); the call is scanned, a value is the text up to `</param>`, CDATA stays exact, well-formed character references are still decoded | `topic/minicpm5-tolerant-param-values` (based on `local`; `mlx_vlm/tools/parsers/minicpm5.py` is byte-identical on upstream `main` 2026-10-19, API read) | not submitted; nothing is posted upstream before the quantbench + agentbench soak (ADR-0008); eejd/py-mlx-vlm#6 |
| `mlx_vlm.server` honours the OpenAI-compatible `chat_template_kwargs` request field (`enable_thinking` resolved like the top-level one, other keys passed to the chat template; before, only a top-level `enable_thinking` reached the template and `qualify`'s form rendered the non-thinking prompt: Qwen3.5-4B-4bit and MiniCPM5-2B-4bit `reasoning` 0/20), and `--reasoning-parser qwen3` (reads only `<think>`/`</think>`, one state machine for stream and whole reply: every leading block is reasoning, a leading closer is dropped, the content after the leading blocks is verbatim; absent: no change) | `topic/reasoning-parser-chat-template-kwargs` (based on `local`; upstream `main` has no `chat_template_kwargs` in `mlx_vlm/server` by code search 2026-10-22, its gemma4 README documents the form; the closed Blaizzy/mlx-vlm#784 forwarded `extra_body` only; the open Blaizzy/mlx-vlm#2200 edits `GenerationArguments.to_template_kwargs`, `_build_gen_args` and `schemas.py` too: expect a textual conflict in those three files when either lands) | not submitted; nothing is posted upstream before the quantbench + agentbench soak (ADR-0008); eejd/py-mlx-vlm#5 |

Retired: `fix(utils): always run LanguageModel.sanitize for mlx-format checkpoints` (b39e1dfc,
old fork `main`, closed fork PR #1). Upstream's `load_model` sanitizes unconditionally since the
loader refactor, so it is superseded (checked against v0.7.8); the commit survives under
`archive/main-pre-sync-b39e1df`.

`local` was based on v0.7.4 (the version the port shipped). Releases up to v0.7.12 need `mlx>=0.32.4`, `datasets>=4`, `cryptography`, `llguidance`, `mlx-audio>=0.6.2`, `miniaudio` and `opencv-python`; the first two now hold on the local MLX 0.32.4 line, which is why the base is moved.

## Merge of upstream v0.7.12 (2026-11-14)

`local` now contains upstream `v0.7.12` (2026-11-04) by a merge commit (branch `merge/upstream-v0.7.12`; history kept, no force-push, no tag cut). The upstream server was split into the `mlx_vlm/server/` package and its reasoning handling reworked (`starts_in_thinking`, `prompt=`, reasoning removed before tool parsing); ten files conflicted:

- Imports: unions (`prompt_starts_with_bos`, `NaiveStreamingDetokenizer` kept with upstream's `processed_image_key`, `trainer.peft.utils`, runtime imports).
- `app.py`, `responses_state.py`, `openai.py`, `anthropic.py`: upstream's signatures and call sites, with our `prompt_opened_thinking` keyword kept next to upstream's `prompt` for the `--reasoning-parser` grammar; the re-split of `remaining_text` after tool parsing is dropped because upstream removes reasoning before parsing; with `--reasoning-parser`, `parse_assistant_tool_calls` and the streamed tool deltas in `openai.py` (chat and Responses) strip reasoning with our grammar (`ReasoningParserStreamState`, one choice in `make_tool_thinking_state`) instead of upstream's delimiter state, so a call written inside a second leading thinking block is not run and not streamed (found in review; `test_reasoning_parser_does_not_run_a_tool_call_in_a_second_thinking_block`, `test_reasoning_parser_streams_no_call_from_a_second_thinking_block`, chat and Responses, chunk sizes 1/5/1000; it fails on the pre-fix code). Limits: nested thinking markers (`<think>x <think>y</think> <tool_call>..</tool_call></think>`) close the block at the first end marker, in this grammar and upstream's, so a call after an inner end marker still runs; the Anthropic stream's stop-marker check (`tool_output_before_stop`) still uses the delimiter state.
- `schemas.py` (auto-merged, then fixed): upstream's alias that copies `chat_template_kwargs.enable_thinking` into `enable_thinking` also copied a null, which marked the field as set and turned it into False; a null is now "not given" again (`test_chat_template_kwargs_thinking_precedence[null]`).
- Tests: both sides kept.

Status of the carried topics against v0.7.12: tekken serving, the BOS fix and the `--reasoning-parser` grammar are still ours; upstream now honours `chat_template_kwargs.enable_thinking` only, while the topic also passes the other keys to the template; the MiniCPM5 parser upstream (`mlx_vlm/tools/parsers/minicpm5.py`) still parses with `xml.etree.ElementTree`, so the tolerant-value topic is still needed.

## Merge of upstream v0.8.1 (Neywa-Labs, 2026-12)

`local` now contains upstream `v0.8.1` (`36494b42c`) by a merge commit (branch `merge/upstream-v0.8.1`; history kept, no force-push). Upstream's current identity is Neywa-Labs/mlx-vlm. Four files conflicted:

- `utils.py` (`load`): upstream's loading-progress structure with our `processor_kwargs` (options consumed by `load_model` only are not passed to the processor/image-processor loaders: tekken serving).
- `responses_state.py`: both sides kept; upstream's `_parse_response_template` is split out of `_split_thinking`, which keeps our `prompt_opened_thinking` and the `--reasoning-parser` grammar after the template parse; `make_tool_thinking_state` and upstream's `_reasoning_content_template` both stay; `_response_output_items_from_text` takes `prompt_opened_thinking`, `use_template_content` and `finish_reason`.
- `openai.py`: the Responses calls pass our `prompt_opened_thinking` next to upstream's `finish_reason`; chat completions take upstream's template-first split (its fallback `_split_thinking` receives the same `prompt_has_open_thinking` value).
- `tests/test_server.py`: both sides kept.

All four carried topics still hold on v0.8.1: tekken/Devstral serving, no duplicate chat BOS, tolerant MiniCPM5 parameter parsing, and the `--reasoning-parser` grammar with all `chat_template_kwargs` (null `enable_thinking` precedence; a tool call inside a second leading thinking block neither runs nor streams, chat and Responses). `mlx_vlm/tests/test_processors.py` + `test_server.py` pass in full (2277 passed, 36 skipped) with no deselection.

## Merge of upstream v0.8.3 (Neywa-Labs, 2026-12-15)

`local` now contains upstream `v0.8.3` (`d3effe6db`, peeled tag object) by a merge commit (branch `update/2094-v0.8.3`, merged into `origin/local` from `7db2df75`; history kept, no force-push, no tag cut here). `v0.7.12-local01` (`0a03e9f9`) and `7db2df75` remain ancestors. `LOCAL_PATCHES.md` does not exist in this fork; this file is the record. Two files conflicted:

- `server/responses_state.py`: both sides kept. Our `make_tool_thinking_state`, `get_server_reasoning_parser` and `REASONING_PARSERS` stay; `_SPLIT_FIELDS` takes upstream's `("content", *_REASONING_FIELDS)` (upstream `35bdb9bc`, #2896), which adds `thinking` to the split fields.
- `tests/test_server.py`: both sides kept; upstream's `test_thinking_stream_markers`-field parametrization is kept above our `--reasoning-parser`/`chat_template_kwargs` tests.

Upstream changes that auto-merged into preserved files (`server/generation.py`, `utils.py`, `generate/dispatch.py`, `server/cli.py`) keep our `prompt_starts_with_bos`, `processor_kwargs` and `chat_template_kwargs` call sites. `tools/parsers/minicpm5.py`, `models/mistral3/processing_mistral3.py` and `server/schemas.py` resolve byte-identical to `local`, so the tolerant MiniCPM5 values, tekken processing and null `enable_thinking` precedence are unchanged. The MiniCPM5 parser still uses `xml.etree`, so that topic is still needed.

Verified on the merge (`/opt/local/bin/python3.14 -m pytest mlx_vlm/tests/test_server.py mlx_vlm/tests/test_processors.py mlx_vlm/tests/test_cli.py`): no failures; the model-download tests were not run. Dependency note: 0.8.3 imports `httpx` directly, so the MacPorts port adds `py${python.version}-httpx`.

Superseded by upstream: none of the carried topics. Upstream `35bdb9bc` (#2896) took over the reasoning-field tuple in `_SPLIT_FIELDS`; our `--reasoning-parser` grammar still owns the split.

## Merge of upstream v0.8.6 (Neywa-Labs, 2026-12)

`local` now contains upstream `v0.8.6` (`aaa362c0`) by a real merge commit on `integrate/v0.8.6`, based on `origin/local` (`0a5d2266`); history kept, no force-push, no tag cut here. Source: Neywa-Labs/mlx-vlm@aaa362c0. Four files conflicted:

- `utils.py`: **our** `processor_kwargs` filtering (`_MODEL_ONLY_LOAD_KWARGS`) is kept, and so is the tekken `NaiveStreamingDetokenizer` fallback in `load_processor`. Neither exists in upstream v0.8.6.
- `server/generation.py`: the call is `should_add_special_tokens(model_type, processor, prompt)`. The `prompt` argument and `prompt_starts_with_bos` are **ours** (`utils.py`); upstream v0.8.6 takes only `(model_type, processor)`. Our separate check at the call site is dropped because the function already does it. `topic/chat-template-no-double-bos` is still carried by the fork: do not take upstream's side of these lines at the next merge. `test_processors.py` covers it. (The merge commit message of `17955f40` wrongly credits upstream.)
- `tools/parsers/mistral.py`: upstream's tekken parallel-call decoding is kept; our JSON-array string-argument handling and malformed-input errors are kept.
- `server/responses_state.py`: `_split_partial` becomes a static helper with an explicit `check_header` argument, so our whole-reply splitter can keep calling it unbound.

Dependency bounds declared by v0.8.6 (`requirements.txt`): `mlx>=0.32.4`, `transformers>=5.14.0`, `datasets>=4.0.0`, `llguidance>=1.7.0`, `mlx-audio>=0.6.2`, `opencv-python>=4.12.0.88`, `cryptography>=43.0.0`, `httpx>=0.28.1`, `miniaudio>=1.59`, `Pillow>=10.3.0`, `starlette>=1.0.1`, `websockets>=14.0`, `jinja2>=3.1.6` (was 3.1.0), `sentencepiece>=0.2.0`, `tqdm>=4.66.2`, `requests>=2.31.0`, `fastapi>=0.95.1`, `python-multipart>=0.0.9`, and unpinned `uvicorn`, `numpy`. No direct tokenizers pin; it is constrained through transformers. The local MLX 0.32.5 line and transformers 5.27.1 satisfy these. The port must declare the same floors; this was not checked against the Portfile here. `opencv-python` is a distribution name no MacPorts provider registers, so a metadata check reports it missing.

Verification (`/opt/local/bin/python3.14`, interpreter with `PYTHONPATH` set inline to the worktree and `/tmp/llm1127/tok0233`; import check confirmed `tokenizers 0.23.3` from the override, `transformers 5.27.1` and `mlx_vlm` from the worktree):

- `pytest mlx_vlm/tests/test_mistral5.py mlx_vlm/tests/test_processors.py mlx_vlm/tests/test_generation_stream.py mlx_vlm/tests/test_server.py`: 13 failed, 2621 passed, 34 skipped.
- The same `test_processors.py` on untouched `aaa362c0` (extracted with `git archive`): 13 failed, 814 passed, 11 skipped. The 13 failing test ids are identical to the merged tree's (granite_docling x2, embedding_gemma2 x9, dots_ocr x2), so they are pre-existing with transformers 5.27.1, not from the merge.
- Static import check of `mlx_vlm` names imported by the consumers: vllm-metal (`mlx-vlm==0.8.3`, tag `v0.8.3`) and omlx (`36494b42`). Every non-submodule name that the pin defines is still defined in merged HEAD. Static only; not a runtime check.

Not verified: the model-download tests were not run, nothing was loaded or served, and the MacPorts port was not built or installed.

Superseded by upstream: none claimed by this merge. `chat_template_kwargs`, `enable_thinking` null precedence, `--reasoning-parser` and the tolerant MiniCPM5 values were probed in review and still hold.

Behaviour change taken from upstream: the Mistral parser now raises `ValueError` for a space before `[ARGS]`, trailing text after the JSON, and back-to-back calls without `[TOOL_CALLS]`, which the previous fork parser accepted.

Known, not changed (predates this merge): `image_offset` in request `chat_template_kwargs` collides with the explicit argument in `prompt_utils.apply_chat_template` and raises `TypeError`.



