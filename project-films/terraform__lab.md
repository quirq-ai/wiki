<!-- quirq-wiki-generated repo=project-films dir=terraform/lab -->

# project-films / terraform/lab

Source: [terraform/lab](https://github.com/quirq-ai/project-films/tree/main/terraform/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### check.mjs

The Terraform film's source check. It does NOT run Terraform: there is none on this Mac and
nothing may be installed. It reads the public source at fixed tags, plus four public pages,
and prints the lines the film relies on, frame by frame. No login, no keys. node
lab/check.mjs > lab/out.txt A line that is not found prints MISSING and the script ends with
code 1.

[`terraform/lab/check.mjs`](https://github.com/quirq-ai/project-films/blob/main/terraform/lab/check.mjs) · code · 9633 bytes

### out.txt

Txt file `out.txt`. source check, 2026-12-16. Nothing here is a run of Terraform. read at:
hashicorp/terraform@v1.17.3, hashicorp/terraform-provider-aws@v6.75.0, hashicorp/terraform-
provider-random@v3.9.1, hashicorp/go-plugin@v1.8.0, opentofu/opentofu@v1.13.11.

[`terraform/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/terraform/lab/out.txt) · code · 10758 bytes

### shop.tf

Tf file `shop.tf`. The film's example, whole. Made up for the film and never run: there is
no Terraform on this Mac. On screen it is shortened to the lines marked (shown).

[`terraform/lab/shop.tf`](https://github.com/quirq-ai/project-films/blob/main/terraform/lab/shop.tf) · code · 930 bytes

_Generated 2026-12-19 11:08 UTC from `main`._
