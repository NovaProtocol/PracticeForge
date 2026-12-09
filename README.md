# PracticeForge

<div align="center">

![PracticeForge](https://github.projectnova.download/public/project/practiceforge.svg)

</div>

A private competitive-programming practice workspace.

It collects problems, keeps solutions next to the problem statement, and runs submitted code
against the official test cases.

## What it does

A scraper pulls problems and their test cases into the database. Statements can carry hints and
reference solutions.

Submitted code runs in an isolated sandbox with a memory cap, a CPU time limit, no network access
and a process-count ceiling. A runaway loop fails the test case instead of the machine.

An editor runs an attempt against the official cases and reports a verdict per case.

Solutions are kept per problem, so solved and unsolved are visible at a glance.

## Running it

```bash
# env comes from the shell, there is no .env file (see .env.example for the list)
export DEPLOYMENT_TYPE=DEBUG MYSQL_PASS=<pw> API_TOKEN=<token> ACCESS_CODE=<code>
docker compose up -d --build
```

Leaving the enrichment settings blank runs it without generated hints.

## Documentation

Full documentation is served by the stack at `/documentation/`, and the sources are in
[`documentation/docs`](documentation/docs).

It covers the four-stage scraper pipeline, the sandbox limits and how they are enforced, the
database schema, and the execution API.

## License

All rights reserved. See [LICENSE](LICENSE).
