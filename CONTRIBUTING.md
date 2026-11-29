# Contributing

Bug reports, documentation fixes, and focused improvements are welcome. For a larger change, open an issue first and describe the problem, expected behavior, and affected command or component.

Before submitting a pull request, run the relevant checks:

~~~sh
make test && make zipapp
~~~

Use synthetic readings for tests and keep the monitoring path safe on machines without Raspberry Pi hardware. In the pull request, summarize the behavior change and include test output or manual reproduction steps. Do not commit credentials, private user data, or machine-specific output.
