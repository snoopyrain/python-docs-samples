# CLAUDE.md - AI Assistant Guide for python-docs-samples

## Repository Overview

This is **Google Cloud Platform's official Python documentation samples repository**. It contains sample code demonstrating how to use various Google Cloud services with Python. These samples are used in the official documentation at [cloud.google.com](https://cloud.google.com).

**Repository:** GoogleCloudPlatform/python-docs-samples

## Project Structure

```
python-docs-samples/
├── appengine/               # App Engine samples (standard & flexible)
│   ├── standard/            # App Engine Standard (Python 2.7)
│   ├── standard_python37/   # App Engine Standard (Python 3.7)
│   └── flexible/            # App Engine Flexible Environment
├── bigquery/                # BigQuery samples
├── bigtable/                # Cloud Bigtable samples
├── cloud-sql/               # Cloud SQL samples
├── compute/                 # Compute Engine samples
├── datastore/               # Cloud Datastore samples
├── dlp/                     # Data Loss Prevention samples
├── firestore/               # Cloud Firestore samples
├── functions/               # Cloud Functions samples
├── iam/                     # Identity and Access Management samples
├── iot/                     # Cloud IoT Core samples
├── kms/                     # Cloud KMS samples
├── language/                # Natural Language API samples
├── logging/                 # Cloud Logging samples
├── pubsub/                  # Cloud Pub/Sub samples
├── spanner/                 # Cloud Spanner samples
├── speech/                  # Speech-to-Text samples
├── storage/                 # Cloud Storage samples
├── translate/               # Translation API samples
├── video/                   # Video Intelligence samples
├── vision/                  # Vision API samples
├── noxfile.py               # Test automation configuration
├── conftest.py              # Root pytest configuration
├── pytest.ini               # Pytest settings
└── testing/                 # Shared testing utilities
```

## Sample Directory Structure

Each sample typically follows this structure:
```
sample-name/
├── main.py                  # Main sample code
├── main_test.py             # System tests (pytest)
├── requirements.txt         # Pinned dependencies
├── README.md or README.rst  # Sample documentation
└── app.yaml                 # (App Engine samples only)
```

## Development Workflow

### Testing with Nox

Tests are managed using [nox](https://nox.readthedocs.io). Install it globally:
```bash
pip install nox
```

**Common nox commands:**
```bash
# List all available sessions for a sample
nox -k storage -l

# Run linting for a specific sample
nox -s "lint(sample='./storage/cloud-client')"

# Run Python 3.6 tests for a sample
nox -s "py36(sample='./storage/cloud-client')"

# Run Python 2.7 tests for a sample
nox -s "py27(sample='./storage/cloud-client')"

# Run App Engine Standard tests
nox -s "gae(sample='./appengine/standard/storage/api-client')"
```

### Test Environment Setup

System tests require a Google Cloud project. Set environment variables from `testing/test-env.tmpl.sh`:
```bash
export GCLOUD_PROJECT=your-project-id
export CLOUD_STORAGE_BUCKET=$GCLOUD_PROJECT
# Additional variables as needed per sample
```

### Running pytest Directly

For a specific sample directory:
```bash
cd storage/cloud-client
pip install -r requirements.txt
pip install -r ../../testing/requirements.txt
pytest
```

## Code Style and Conventions

### Python Style
- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) and [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
- 4 spaces for indentation
- 79-character line limit
- Use single quotes (`'`) except for docstrings (`"""`)
- `CamelCase` for classes, `snake_case` for everything else
- `CAP_WITH_UNDERSCORES` for constants

### Import Order
Imports should be in three sections separated by blank lines:
1. Standard library
2. Third-party packages
3. Package-local modules

### Linting
```bash
# Run flake8 linting
nox -s "lint(sample='./path/to/sample')"
```

Flake8 configuration ignores: `E121,E123,E126,E226,E24,E704,W503,W504,I100,I201,I202`

## Sample File Requirements

### License Header (Required)
Every Python file must start with:
```python
# Copyright 2017 Google, Inc.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#    http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
```

### Shebang (CLI applications only)
```python
#!/usr/bin/env python
```

### Module Docstring (Required)
```python
"""This application demonstrates how to perform basic operations on blobs
in a Google Cloud Storage bucket.

For more information, see the README.md under /storage and the documentation
at https://cloud.google.com/storage/docs.
"""
```

### Region Tags for Documentation
Use region tags to mark code snippets for inclusion in documentation:
```python
# [START storage_upload_file]
from google.cloud import storage

def upload_file(bucket_name, source_file, destination_name):
    storage_client = storage.Client()
    bucket = storage_client.bucket(bucket_name)
    blob = bucket.blob(destination_name)
    blob.upload_from_filename(source_file)
# [END storage_upload_file]
```

## Writing Tests

### Test Conventions
- Use **pytest-style** tests with plain `assert` statements
- Tests are **system tests** - they hit real Google Cloud services
- Test files should be named `*_test.py`
- Avoid strict assertions - API output formats may change
- Tests run against Python 2.7 and 3.6

### Test File Structure
```python
# Copyright header...

import os
import pytest
from google.cloud import storage

import snippets  # Import the sample module

BUCKET = os.environ['CLOUD_STORAGE_BUCKET']

@pytest.fixture
def test_blob():
    """Provides a pre-existing blob in the test bucket."""
    bucket = storage.Client().bucket(BUCKET)
    blob = bucket.blob('test_sigil')
    blob.upload_from_string('test content')
    return blob

def test_list_blobs(test_blob, capsys):
    snippets.list_blobs(BUCKET)
    out, _ = capsys.readouterr()
    assert test_blob.name in out
```

### Testing Dependencies
Core testing dependencies in `testing/requirements.txt`:
- pytest
- pytest-cov
- flaky (for retry on flaky tests)
- mock
- WebTest (for web app testing)

## Requirements Files

Every sample must have a `requirements.txt` with **pinned** dependencies:
```
google-cloud-storage==1.15.0
google-cloud-pubsub==0.39.1
```

## Command-Line Application Pattern

For CLI samples using argparse:
```python
if __name__ == '__main__':
    parser = argparse.ArgumentParser(
        description=__doc__,
        formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument('bucket_name', help='Your Cloud Storage bucket.')

    subparsers = parser.add_subparsers(dest='command')
    subparsers.add_parser('list', help=list_blobs.__doc__)

    upload_parser = subparsers.add_parser('upload', help=upload_blob.__doc__)
    upload_parser.add_argument('source_file_name')
    upload_parser.add_argument('destination_blob_name')

    args = parser.parse_args()

    if args.command == 'list':
        list_blobs(args.bucket_name)
    elif args.command == 'upload':
        upload_blob(args.bucket_name, args.source_file_name, args.destination_blob_name)
```

## Web Application Pattern (Flask)

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    """Return a friendly HTTP greeting."""
    return 'Hello World!'

if __name__ == '__main__':
    # Development server - production uses Gunicorn
    app.run(host='127.0.0.1', port=8080, debug=True)
```

## CI/CD

- **Travis CI**: Main CI system (`.travis.yml`)
- **Kokoro**: Google's internal CI (`.kokoro/` directory)
- Tests run on PRs and filter to only test changed samples

## Key Files Reference

| File | Purpose |
|------|---------|
| `noxfile.py` | Test automation and session definitions |
| `conftest.py` | Root pytest fixtures |
| `pytest.ini` | Pytest configuration |
| `testing/requirements.txt` | Shared test dependencies |
| `testing/test-env.tmpl.sh` | Environment variable template |
| `AUTHORING_GUIDE.md` | Detailed sample authoring guidelines |
| `CONTRIBUTING.md` | Contribution guidelines |

## Best Practices for AI Assistants

1. **Always include license headers** when creating new files
2. **Pin all dependencies** in requirements.txt
3. **Use region tags** for code meant for documentation
4. **Write system tests** that use real GCP services (minimal mocking)
5. **Follow existing patterns** - reference `storage/cloud-client/` as a canonical example
6. **Prefer functions over classes** for samples
7. **Use descriptive parameter names** (e.g., `bucket_name` not `bucket`)
8. **Include module docstrings** with references to documentation
9. **Run linting** before submitting: `nox -s "lint(sample='./your/sample')"`
10. **Test both Python 2.7 and 3.6** compatibility (except App Engine Standard Python 3.7 and Cloud Functions which are Python 3 only)
