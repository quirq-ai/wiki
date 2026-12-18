<!-- quirq-wiki-generated repo=minutes dir=tests -->

# minutes / tests

Source: [tests](https://github.com/quirq-ai/minutes/tree/main/tests) in [minutes](https://github.com/quirq-ai/minutes).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

Empty file `__init__.py` in the source tree. It is present (often as a placeholder or
`.gitkeep` stand-in) but contains no content to describe.

[`tests/__init__.py`](https://github.com/quirq-ai/minutes/blob/main/tests/__init__.py) · empty · 0 bytes

### test_accounts.py

Signing in on a server, and keeping people's recordings apart. Runnable as a script via `if
__name__ == '__main__'`. Classes: `Clerk`, `OnAServer`, `SigningIn`, `Apart`, `Sharing`,
`Uploads`. Functions: `publishable`. Contains tests.

[`tests/test_accounts.py`](https://github.com/quirq-ai/minutes/blob/main/tests/test_accounts.py) · code · 23382 bytes

### test_compress.py

Compressing a recording: the original is only replaced by something smaller that is known to
be whole. Runnable as a script via `if __name__ == '__main__'`. Classes: `Squeezing`,
`FromThePage`. Functions: `film`, `until`. Contains tests.

[`tests/test_compress.py`](https://github.com/quirq-ai/minutes/blob/main/tests/test_compress.py) · code · 13143 bytes

### test_minutes.py

Run with: python -m unittest (from the project folder, inside its environment) Runnable as a
script via `if __name__ == '__main__'`. Classes: `Case`, `Saving`, `Finishing`, `WakingUp`,
`AddingFiles`, `OnlyThisComputer`. Functions: `capture`, `loudest`, `ask`. Contains tests.

[`tests/test_minutes.py`](https://github.com/quirq-ai/minutes/blob/main/tests/test_minutes.py) · code · 11585 bytes

### test_speech.py

The whole way from a recorded call to its transcript, with the real speech model and a voice
from the operating system. Runnable as a script via `if __name__ == '__main__'`. Classes:
`Speech`. Functions: `spoken`. Contains tests.

[`tests/test_speech.py`](https://github.com/quirq-ai/minutes/blob/main/tests/test_speech.py) · code · 4415 bytes

### test_transcripts.py

Everything about transcripts except the speech model itself, which test_speech.py tries.
Runnable as a script via `if __name__ == '__main__'`. Classes: `WhoSaidWhat`, `Blocks`,
`Queue`, `GettingTheModel`, `Limits`, `Asking`. Functions: `words`. Contains tests.

[`tests/test_transcripts.py`](https://github.com/quirq-ai/minutes/blob/main/tests/test_transcripts.py) · code · 14276 bytes

_Generated 2026-12-18 11:41 UTC from `main`._
