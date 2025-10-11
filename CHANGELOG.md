# CHANGELOG

## Create a new version

```sh
rm -rf dist/ build/
python3 -m pip install --upgrade pip
python3 -m pip install --upgrade build
python3 -m build
python3 -m pip install --upgrade twine
# create egg-info folder
python3 -m twine upload dist/* --verbose
# use __token__ auth
# enter token
```

## 20225-10-11

- Change wording: "making" to "Indexing"

## 2025-03-13

- Add images extensions

## 2025-09-10

- Add `--skip-exists` flag

## 2024-10-29

- Create package
