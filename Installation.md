If you want to install PyMMseqs, you can either use pip, or you can downlod a docker image.

## pip
Right now the project is only uploaded to testpypi, but soon it will be available on official pypi website.
To install it use:
```python
pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple pymmseqs
```

## Docker Image
There are two images available

### alpine
```python
docker pull heispv/pymmseqs:alpine
```

### debian
```python
docker pull heispv/pymmseqs:debian
```
