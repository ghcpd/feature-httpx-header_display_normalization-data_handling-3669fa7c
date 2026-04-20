# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_main.py::test_auth tests/test_main.py::test_binary tests/test_main.py::test_follow_redirects tests/test_main.py::test_get tests/test_main.py::test_json tests/test_main.py::test_post tests/test_main.py::test_redirects tests/test_main.py::test_verbose -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
