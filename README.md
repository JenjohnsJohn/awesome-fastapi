# awesome-fastapi

FastAPI resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [fastapi.tiangolo.com](https://fastapi.tiangolo.com/)
- [docs.pydantic.dev](https://docs.pydantic.dev/)
- [www.starlette.io](https://www.starlette.io/)
- [www.python-httpx.org](https://www.python-httpx.org/)

## Practical comparison

Override a repository dependency in a test. Submit a malformed record and verify the repository is never called.

Compare response models with returning raw dictionaries containing private fields.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
