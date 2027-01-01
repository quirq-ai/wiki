<!-- quirq-wiki-generated repo=recipes dir=examples/container-image -->

# recipes / examples/container-image

Source: [examples/container-image](https://github.com/quirq-ai/recipes/tree/main/examples/container-image) in [recipes](https://github.com/quirq-ai/recipes).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### Dockerfile

Container build file `Dockerfile`. Base image
`busybox:1.37@sha256:5b0da975d434fb4475a57a353c505122dffbe8b066b7414a3a4391e20bc41028`.
Starts with `["sh", "-c", "exec httpd -f -v -p 0.0.0.0:${PORT:-8080} -h /www"]`.
Instructions used: `FROM`, `COPY`, `CMD`.

[`examples/container-image/Dockerfile`](https://github.com/quirq-ai/recipes/blob/main/examples/container-image/Dockerfile) · other · 256 bytes

_Generated 2027-01-01 14:03 UTC from `main`._
