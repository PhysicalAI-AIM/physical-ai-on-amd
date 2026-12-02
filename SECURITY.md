# Security policy

## Reporting a vulnerability

Use GitHub **Security → Report a vulnerability** to submit a private report. Do not put exploit details,
credentials, or sensitive logs in a public issue.

Relevant reports include:

- a notebook, script or image that leaks an API key, token or credential into outputs, logs or committed files;
- Dockerfiles or build scripts that fetch unpinned or unverified artifacts;
- code that sends course data or keys to an endpoint the course README does not name.

## API keys in courses

Some courses call a hosted model API ([vLLM Semantic Router · System Duo](https://app.vllm-sr.ai/)). Its key is
personal:

- keep it in an environment variable (`VLLM_SR_API_KEY`) or `~/.config/vllm-sr/key`, never in a notebook cell,
  a committed file, or a shared screen;
- clear notebook outputs before committing; the repository's `.gitignore` excludes common key files, but it does
  not inspect notebook contents;
- revoke a leaked key at once with `DELETE https://app.vllm-sr.ai/api/keys/self` and make a new one.

## Trust boundary

Course images run third-party code fetched from upstream at build time. Build from a reviewed commit, and do not
run course containers with production credentials.
