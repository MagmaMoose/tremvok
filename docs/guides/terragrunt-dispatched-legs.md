# Apply per-environment legs from one job

An estate split into per-environment legs runs each leg in its own GitHub environment, with
that environment's state key, provider token and OIDC identity, on that environment's runner
group. Without help that means one job per leg, plus a chain of apply jobs, because
`max-parallel: 1` limits a matrix but does not order it.

The alternative is one parent job that dispatches each leg's workflow and waits for it. A
dispatched leg's event is `workflow_dispatch`, which authorises nothing on its own, so the leg
takes its authorisation from the run that dispatched it:

```yaml
- uses: MagmaMoose/tremvok@v2
  with:
    target: terragrunt
    terragrunt-pull-request: ${{ inputs.pull_request }}
    terragrunt-authorised-by-run: ${{ inputs.authorised_by_run }}   # the parent's github.run_id
    terragrunt-authorising-workflow: .github/workflows/terragrunt-legs.yml
```

A copy-ready pair is in the examples:
[`terragrunt-legs.yml`](https://github.com/MagmaMoose/tremvok/blob/main/examples/terragrunt-legs.yml),
the parent, and
[`terragrunt-leg.yml`](https://github.com/MagmaMoose/tremvok/blob/main/examples/terragrunt-leg.yml),
the leg.

## What the leg checks

The leg reads the run from the API. It does not trust anything passed as an input, because
anyone who can dispatch a workflow can set its inputs. It applies only when all of these hold:

- the run belongs to this repository and is a run of `terragrunt-authorising-workflow`;
- the run is still in progress;
- that workflow file is the same at the run's commit as on the default branch, so a pull
  request that edits the parent cannot authorise anything;
- and one of these is true:
    - **`pull_request_review`**: the run is for the pull request named by
      `terragrunt-pull-request` and for the commit the leg checked out, and that pull request
      has an independent approval given for that commit;
    - **`push`**: the push went to the default branch, its commit is the one the leg checked
      out, and `terragrunt-apply-on-merge` finds the merged pull request and its approval, the
      same as a push run;
    - **`terragrunt-apply: force`**: the login that started the run is in
      `terragrunt-apply-operators`. The leg's own actor does not count.

In every other case the leg plans and gives the reason in its check, its sticky comment and the
step summary. That includes a run that cannot be read. A dispatch with no run id behaves as it
always has: it plans, and only an operator's `force` applies.

The leg needs `actions: read`, `contents: read` and `pull-requests: read` to read the run, the
workflow file and the reviews. Give each leg its own `terragrunt-check-name` so that every leg
keeps its own check and its own comment.

## Limits

- The run object does not name the review that started it. That is why the leg counts only an
  approval whose latest review is for the commit it checked out. An approval left on an older
  commit, or one that was later edited, does not count.
- A pull request from a fork has no `pull_requests` entry on its runs, so its legs never apply
  through this path.
