# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**IMPORTANT**: This is the OpenJDK JSON API implementation project. Read `CODING_STYLE_LLM.md` for Java coding standards and JEP 467 documentation format.

## Project Overview

This is the OpenJDK source repository implementing a new JSON API for Java (RFC 8259 compliant). The JSON API is being developed as a preview feature for JDK 99+ in the `java.util.json` package.

## Quick Development Scripts

### Top-level Scripts

This repository provides convenient wrapper scripts for running the built JDK tools:

- **`./java`** - Runs the built JDK's java executable with proper environment setup
- **`./javac`** - Runs the built JDK's javac compiler with proper environment setup

Both scripts automatically set `JAVA_HOME` and `JDK_HOME` environment variables to the built JDK image directory and execute the respective binaries.

### Development Commands

```bash
# Use the built JDK for testing
export JAVA_HOME=/Users/Shared/jdk-sandbox/build/macosx-aarch64-server-release/images/jdk
./java -enable-preview --source 99 JsonDemo.java

# Compile with the built JDK
./javac -enable-preview --source 99 JsonDemo.java

# Run JSON demo
./java -enable-preview JsonDemo
```

## Build Commands

### Initial Setup

```bash
# Configure build environment (required first time)
bash configure

# Download and configure jtreg for testing (required for running tests)
curl -L https://builds.shipilev.net/jtreg/jtreg-7.5.2+1.zip -o jtreg.zip
unzip jtreg.zip && mv jtreg-7.5.2+1 jtreg
bash configure --with-jtreg=/Users/Shared/jdk-sandbox/jtreg
```

### Test Commands

```bash
# Run tier1 tests (includes JSON tests)
make test-tier1

# Run specific JSON tests
make test TEST=java/util/json

# Run with parallel execution and timeout factor
make test TEST=java/util/json JTREG="JOBS=8;TIMEOUT_FACTOR=2"

# Run a single test method
make test TEST=java/util/json TEST_OPTS="-Dtest.method=testSpecificMethod"
```

## Architecture

### JSON API Structure

- **Main API**: `src/main/java/Json.java` - Entry point with static factory methods
- **Type Hierarchy**: Sealed interface `JsonValue` with implementations:
  - `JsonObject`, `JsonArray`, `JsonString`, `JsonNumber`, `JsonBoolean`, `JsonNull`
- **Implementation**: `src/main/java/json/` - Concrete implementations (*Impl.java files)
- **Parser**: `src/main/java/json/JsonParser.java` - Recursive descent parser

### Key Design Patterns

- **Algebraic Data Types (ADTs)**: Sealed interfaces with pattern matching
- **Immutability**: All JSON values and underlying data are immutable
- **Lazy Evaluation**: JsonNumber and JsonString use lazy value procurement
- **Preview Feature**: Requires `@enablePreview` annotation and `--enable-preview` flag

### Testing Architecture

- **jtreg framework**: Primary test framework for JDK tests
- **Test location**: `test/jdk/java/util/json/`
- **JUnit 5**: Used for unit test implementation within jtreg
- **Microbenchmarks**: JMH benchmarks in `test/micro/org/openjdk/bench/java/util/json/`

## Development Guidelines

### Code Standards

- Follow JEP 467 Markdown documentation format (`///` not `/**`)
- Use pattern matching with sealed interfaces
- Maintain RFC 8259 JSON specification compliance
- Package-private by default, minimal public API
- Use records for immutable data structures

### Testing Requirements

- All tests must use `@enablePreview` annotation
- Tests require `--enable-preview` flag
- Use jtreg framework with `@test` and `@run junit` directives
- Follow existing test patterns in `test/jdk/java/util/json/`

### Performance Considerations

- Parser uses optimized recursive descent approach
- Lazy evaluation for number and string values
- Duplicate key detection during parsing
- Immutable data structures for thread safety

## Common Development Tasks

### Adding New JSON API Features

1. Update appropriate interface in `src/main/java/`
2. Implement in corresponding `src/main/java/json/*Impl.java`
3. Add comprehensive tests in `test/jdk/java/util/json/`
4. Update `Json.java` if adding static factory methods
5. Run full test suite with `make test-tier1`

### Debugging Parser Issues

1. Enable detailed logging in `JsonParser.java`
2. Use `JsonParseException` for error reporting with path/row/column
3. Test with `TestParse.java` and related parsing tests
4. Verify RFC 8259 compliance

### Performance Testing

1. Use JMH benchmarks in `test/micro/org/openjdk/bench/java/util/json/`
2. Run with `make test TEST=micro:org.openjdk.bench.java.util.json`
3. Compare against baseline JDK JSON performance

## Important Notes

- This is a preview feature - APIs may change
- All JSON implementations must be immutable
- Parser rejects duplicate object keys (RFC 8259 compliance)
- Error messages include path, row, and column information
- Lazy evaluation used for performance optimization
- This laptop is MacOS on Apple Silicon
- There is a top level ./java script that runs the jdk that has been built
