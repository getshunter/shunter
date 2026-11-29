# Ready-to-copy CI wrappers

Each file below is actual output from `shunt ci-setup <provider> tinyxml2.flowbook --flow test --runner-version 0.3.0.1191 --ci-os linux` in this repository. Replace the Flowbook path and provider project settings as needed, then review the generated file before use.

| Provider | File | Where the HTML report appears | Configuration needed | Validation status |
| --- | --- | --- | --- | --- |
| GitHub Actions | [`github.yml`](github.yml) | `Shunter Report` artifact; the job summary links to it | Commit the file under `.github/workflows/`; grant the documented summary/check permissions | Template generated locally; no live run in this docs change |
| GitLab CI | [`gitlab.yml`](gitlab.yml) | `Flow report` job artifact; report link annotation appears in the job | Enable GitLab Pages if using the stable Pages URL; otherwise open the artifact file | Experimental; live provider validation pending |
| Azure Pipelines | [`azure.yml`](azure.yml) | Pipeline summary link backed by the build artifact container | Commit as `azure-pipelines.yml`; enable test results publishing if JUnit artifacts are used | Experimental; live provider validation pending |
| Jenkins | [`Jenkinsfile`](Jenkinsfile) | Archived `.shunter/Shunter-run-log.html`; `Open Shunter log` HTML Publisher page | The generated Jenkinsfile calls HTML Publisher, so install/configure that plugin. Configure Jenkins CSP using your administrator's approved policy; never weaken CSP. | Template generated locally; plugin-specific live behavior unverified |
| Bamboo Specs | [`bamboo.yml`](bamboo.yml) | Build result's `Shunter Report` artifact | Replace `PROJECT` and `FLOW`, enable Bamboo Specs, and retain the artifact | Local generation only; live Bamboo validation pending |

Copy the selected file into the provider's expected location and keep it beside the original CI configuration during comparison. The generated wrappers pin runner `0.3.0.1191`.
