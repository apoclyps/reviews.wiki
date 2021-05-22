### Steps to test during installation

```bash
# from the root of the checked out repository ~/workspace/reviews
python -m reviews -h
```

```bash
# from the root of the checked out repository ~/workspace/reviews
./cli-runner.py
```

```bash
# from the root of the checked out repository ~/workspace/reviews
python -m venv env
source env/bin/activate
python -m pip install -e .
command -v reviews
reviews -h
```

```bash
# from the root of the checked out repository ~/workspace/reviews
python -m venv env
source env/bin/activate
python -m pip install .
cd /tmp/
/path/to/repo/env/bin/reviews -h
```