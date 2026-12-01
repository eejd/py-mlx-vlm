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

