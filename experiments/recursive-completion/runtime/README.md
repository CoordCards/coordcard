# Independent initialization runtime

This is an opt-in local pilot, not an autonomous development system. Python 3.11+ and an OpenAI API project/key with access to a user-selected model are required. API billing is separate from ChatGPT. No credentials are committed. Run from a clean checkout of the experimental branch:

    export OPENAI_API_KEY=... # set securely in your shell, never in Git
    export COORDCARD_MODEL=... # choose an available model
    python experiments/recursive-completion/runtime/pilot.py --dry-run
    python experiments/recursive-completion/runtime/pilot.py --run

The dry run makes no API calls. The run performs five separate stateless API requests, each in its own subprocess, with its own card and shared pinned source materials. Responses are withheld from peers until all initial responses exist. No agent receives tools or GitHub credentials. Output is local under .git/coordcard-pilot/; review for sensitive information before publishing. Each run records revision, input hashes, model, response ID and output. No automatic approval, merge, publication, retries or recurring execution. A second-stage independent peer review and negotiated handshake must precede development. This pilot does not establish persistent autonomous agents or prove model diversity. Set an API project budget and inspect model pricing before running.
