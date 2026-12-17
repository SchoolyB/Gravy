<p align="center">
  <img src="./gravy.png" alt="Gravy Logo" width="180" />
</p>

<h1 align="center">Gravy</h1>

<p align="center">
  <strong>WIP</strong> | A lightweight build automation tool for Grayscale, written in Grayscale.
</p>

## Overview

Gravy simplifies building, running, and watching Grayscale programs through a single CLI. Programs can be managed individually or collectively through a manifest file.

## Features

- Written entirely in Grayscale.
- Sequential and concurrent program execution via threads.

## Getting Started

### Prerequisites

- [Grayscale compiler](https://github.com/grayscale-lang/grayscale)

### Installation

Clone the repository and build Gravy from source.

```sh
git clone https://github.com/SchoolyB/Gravy.git
cd Gravy
```

## Usage

### Individual Programs

```sh
./main build program.gray
./main run program.gray
./main watch program.gray
```

### Manifest

Gravy uses a `programs.manifest.gravy` file in the project root to manage multiple programs.

```yaml
COMMAND: run
RUN_TYPE: CONCURRENT
PROGRAMS: ./foo.gray, ./bar.gray, ./baz.gray
```

Execute the manifest as configured:

```sh
./main --manifest
```

### Configuration

| Field | Description |
|---|---|
| `COMMAND` | Operation to perform: `build`, `run`, or `watch`. |
| `RUN_TYPE` | Execution mode: sequential or concurrent. |
| `PROGRAMS` | Comma-separated paths to Grayscale source files. |