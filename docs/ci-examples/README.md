# Ready-to-copy CI wrappers

Each wrapper below was generated with `shunt ci-setup <provider> tinyxml2.flowbook --flow test --runner-version 0.9.0.1483 --ci-os linux`. Expand any file under [Wrapper files](#wrapper-files) to view or copy it, replace the Flowbook path and provider settings for your project, and review the file before committing.

| Provider | File | Where the HTML report appears | Configuration needed | Validation status |
| --- | --- | --- | --- | --- |
| GitHub Actions | `github.yml` | `Shunter Report` artifact; the job summary links to it | Commit under `.github/workflows/`; grant the documented summary/check permissions | Public Action and generated wrappers validated live on Windows and Linux |
| GitLab CI | `gitlab.yml` | `Flow report` job artifact; report link annotation appears in the job | Enable GitLab Pages if using the stable Pages URL; otherwise open the artifact file | Integration and generated wrappers validated live on Windows and Linux |
| Azure Pipelines | `azure.yml` | Pipeline summary link backed by the build artifact container | Commit as `azure-pipelines.yml`; enable test results publishing if JUnit artifacts are used | Integration and generated wrappers validated live on Windows and Linux |
| Jenkins | `Jenkinsfile` | Archived `.shunter/Shunter-run-log.html`; `Open Shunter log` HTML Publisher page | Install/configure the HTML Publisher plugin. Configure Jenkins CSP using your administrator's approved policy; never weaken CSP. | Integration and generated wrappers validated live on Windows and Linux (local Docker controller) |
| Bamboo Specs | `bamboo.yml` | Build result's `Shunter Report` artifact | Replace `PROJECT` and `FLOW`, enable Bamboo Specs, and retain the artifact | Experimental; live Bamboo validation pending |

Copy the selected wrapper into your provider's expected location and keep it beside your original CI configuration during comparison. These wrappers pin runner `0.9.0.1483`.
