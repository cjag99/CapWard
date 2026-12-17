# CapWard

This is the main repository for the CapWard app. It brings the project together by including the frontend and backend as Git submodules.

## Repository structure

```
CapWard/
├── frontend/   # submodule: client app
├── backend/    # submodule: server / API
└── README.md
```

> The `frontend` and `backend` submodules have not been added yet.

## Getting started

Clone the repo together with its submodules:

```bash
git clone --recurse-submodules <repo-url>
```

If you already cloned it without submodules:

```bash
git submodule update --init --recursive
```

## Updating submodules

Pull the latest commits for every submodule:

```bash
git submodule update --remote --merge
```

Then commit the updated submodule references in this repo.

## Contributing

Frontend and backend code lives in their own repositories. Make code changes there. This repo only records which commit of each submodule is in use.
