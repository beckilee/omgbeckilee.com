---
tags:
  - Documentation
  - Procedure
  - Code samples
  - Policy-as-code
  - Infrastructure-as-code
---

# Regula pre-commit hook

[View PDF](pdfs/doc-regula-precommit-hook.pdf){ target="_blank" rel="noopener noreferrer" }

[![Regula pre-commit hook screenshot](images/thumb-doc-regula-precommit-hook.png)](pdfs/doc-regula-precommit-hook.pdf){ target="_blank" rel="noopener noreferrer" }

I wrote this **procedure** to explain how to use a pre-commit hook to check infrastructure-as-code for policy violations before the code is committed. An engineer provided the initial `.pre-commit-config.yaml` configuration. I modified the hook slightly, and then I tested it on HashiCorp Terraform and AWS CloudFormation configurations I had written.
