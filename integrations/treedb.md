---
layout: integration
name: TreeDB
description: TreeDB DocumentStore and dense embedding retriever for Haystack pipelines.
authors:
    - name: Michael Seiler
      socials:
        github: snissn
repo: https://github.com/snissn/gomap/tree/main/clients/python/treedb_haystack
type: Document Store
report_issue: https://github.com/snissn/gomap/issues
version: Haystack 2.0
toc: true
---

### **Table of Contents**

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

TreeDB's Haystack integration provides a service-backed `DocumentStore` and dense embedding retriever for Haystack 2.x:

- `TreeDBDocumentStore`
- `TreeDBEmbeddingRetriever`

The integration talks to TreeDB's pre-alpha HTTP/JSON document service through the `treedb-client` package in the same repository. The current MVP supports Haystack-shaped documents, metadata filters, and exact dense-vector retrieval. It intentionally does not expose keyword or hybrid retrieval yet, and it does not emulate unsupported search modes with client-side document scans.

## Installation

TreeDB's Python packages currently live in the `snissn/gomap` repository and can be installed from a local checkout:

```bash
git clone https://github.com/snissn/gomap.git
cd gomap
python3 -m venv .venv-treedb-haystack
. .venv-treedb-haystack/bin/activate
python -m pip install -U pip
python -m pip install -e clients/python/treedb_client
python -m pip install -e clients/python/treedb_haystack
```

Start the TreeDB document service before running a pipeline:

```bash
go run ./cmd/treedb-document-service \
  -dir /tmp/treedb-document-service \
  -addr 127.0.0.1:7120 \
  -profile command_wal_durable
```

## Usage

```python
from haystack import Document, Pipeline
from haystack.document_stores.types import DuplicatePolicy
from haystack_integrations.components.retrievers.treedb import TreeDBEmbeddingRetriever
from haystack_integrations.document_stores.treedb import TreeDBDocumentStore

store = TreeDBDocumentStore(
    base_url="http://127.0.0.1:7120",
    index="haystack_docs",
    embedding_dimension=3,
    similarity="cosine",
)

store.write_documents(
    [
        Document(
            id="treedb-overview",
            content="TreeDB stores Haystack documents behind a service API.",
            embedding=[1.0, 0.0, 0.0],
            meta={"repo": "snissn/gomap", "language": "python"},
        ),
        Document(
            id="haystack-overview",
            content="Haystack pipelines connect components such as retrievers.",
            embedding=[0.0, 1.0, 0.0],
            meta={"repo": "snissn/gomap", "language": "docs"},
        ),
    ],
    policy=DuplicatePolicy.OVERWRITE,
)

pipeline = Pipeline()
pipeline.add_component("retriever", TreeDBEmbeddingRetriever(document_store=store, top_k=1))
result = pipeline.run({"retriever": {"query_embedding": [1.0, 0.0, 0.0]}})
print(result["retriever"]["documents"][0].id)
```

For code-search metadata examples with fields such as `repo`, `path`, `language`, `symbol`, `start_line`, `end_line`, and `chunk_kind`, see the runnable examples in [`clients/python/treedb_haystack/examples`](https://github.com/snissn/gomap/tree/main/clients/python/treedb_haystack/examples).

## License

The TreeDB Haystack integration is distributed with the `snissn/gomap` repository under the MIT License.
