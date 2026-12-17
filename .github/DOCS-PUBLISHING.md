# Documentation publishing retired

The docs.unset.sh website and unset-sh/docs repository have been deleted. The docs-mirror workflow is removed; there is no publishing destination or active mirror.

Documentation remains under docs/ and recipes/. The normal validate workflow continues to check this repository. scripts/docs-export.ts remains a local, tested export utility; it does not publish or use credentials.

The old docs-mirror environment and any DOCS_DEPLOY_KEY are no longer used by this repository. No replacement publishing destination is configured.
