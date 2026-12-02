# soundanalysis

Safe Rust bindings for Apple's [SoundAnalysis](https://developer.apple.com/documentation/soundanalysis) framework on macOS.

> **Status:** v0.7 keeps full public macOS `SoundAnalysis.framework` coverage against the Xcode 26.5 SDK (the 27.0 headers are unchanged) and provides async `AsyncAudioFileAnalyzer` and `AsyncAudioStreamAnalyzer` wrappers. See [`COVERAGE.md`](COVERAGE.md) for complete API mapping.

## Installation

```toml
[dependencies]
soundanalysis = { version = "0.7", features = ["async"] }
```

Leave out `features` if you don't need the async analyzers.

## Requirements

- macOS 13 or later, the deployment target of the Swift bridge, and a Swift toolchain (Xcode or the Command Line Tools) to build it.
- `start_live_classification()` records from the default input device. The app needs `NSMicrophoneUsageDescription` in its `Info.plist` (and the `com.apple.security.device.audio-input` entitlement when sandboxed), and the system asks the user for microphone access the first time. Without an input device it returns `SAError::AnalysisFailed`.

Build an `x86_64` macOS binary with a deployment target of macOS 13.0 or later. Rust builds
`x86_64` macOS binaries for macOS 10.12 by default. With that target, the binary loads the Swift runtime
through `@rpath` and stops at launch with an error such as
`Library not loaded: @rpath/libswiftCore.dylib`. Set `MACOSX_DEPLOYMENT_TARGET=13.0` in the
environment, or set it for the project in `.cargo/config.toml`:

```toml
[env]
MACOSX_DEPLOYMENT_TARGET = "13.0"
```

Cargo does not link the binary again when only this variable changes, so run `cargo clean`
after you set it.

## Quick start

```rust,no_run
use soundanalysis::prelude::*;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let results = classify_file("target/utterance.aiff")?;
    for result in &results {
        if let Some(top) = result.top() {
            println!(
                "[{:.2}s+{:.2}s] {} ({:.2})",
                result.time_start,
                result.time_duration,
                top.identifier,
                top.confidence
            );
        }
    }

    println!("known classes: {}", known_classifications()?.len());
    Ok(())
}
```

## Low-level framework surface

```rust,no_run
use soundanalysis::prelude::*;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut request = ClassifySoundRequest::version1()?;
    request.set_overlap_factor(0.25)?;

    if let TimeDurationConstraint::Range(range) = request.window_duration_constraint()? {
        request.set_window_duration(range.start_seconds.max(0.5))?;
    }

    let mut analyzer = AudioFileAnalyzer::new("target/utterance.aiff")?;
    analyzer.add_request(
        &request,
        ResultsObserverFns::new(|_request, result| {
            if let Some(top) = result.top() {
                println!("{} {:.2}", top.identifier, top.confidence);
            }
        }),
    )?;
    analyzer.analyze()?;
    Ok(())
}
```

For real-time use, `AudioStreamAnalyzer` accepts interleaved or planar PCM buffers (`f32`, `f64`, `i16`, `i32`) of up to `u32::MAX` frames and bytes per channel buffer, and `start_live_classification()` keeps the high-level microphone convenience API. Its handler receives `LiveEvent::Update` for each classification, `LiveEvent::Failed` when the analysis reports an error, and `LiveEvent::Completed` when the session stops. If you prefer Apple naming, the crate now re-exports `SNClassifySoundRequest`, `SNClassifierIdentifier`, `SNAudioFileAnalyzer`, `SNAudioStreamAnalyzer`, `SNClassificationResult`, `SNClassification`, `SNTimeDurationConstraint`, `SNTimeRange`, `SNRequest`, `SNResult`, `SNResultsObserving`, `SNErrorDomain()`, and `SNErrorCode` alongside the ergonomic Rust names. The raw SDK error identifiers are also available as `error_domain()` and `ErrorCode` while `SAError` remains the higher-level operational error type.

## Examples

- `cargo run --example 01_classify_file`
- `cargo run --example 02_known_classes`
- `cargo run --all-features --example 03_smoke_surface`
- `cargo run --example 04_apple_aliases`
- `cargo run --example 05_custom_model_request`
- `cargo run --features async --example 04_async_classify_file`

## Async API

The `async` feature (which enables `stream`) provides:

- `AsyncAudioFileAnalyzer`, which dereferences to `AudioFileAnalyzer` for request management and adds an async `analyze()` and `add_request_stream()`
- `AsyncAudioStreamAnalyzer` + `AudioStreamAnalysisStream` for bounded async event streams over `SNAudioStreamAnalyzer`

`AsyncAudioFileAnalyzer` looks like this:

```rust,ignore
use soundanalysis::async_api::{AsyncAudioFileAnalyzer, AudioStreamAnalysisEvent};
use soundanalysis::ClassifySoundRequest;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut analyzer = AsyncAudioFileAnalyzer::new("path/to/audio.mp3")?;
    let request = ClassifySoundRequest::version1()?;
    let events = analyzer.add_request_stream(&request, 256)?;
    let reached_end = analyzer.analyze().await?;
    while let Some(AudioStreamAnalysisEvent::Result(result)) = events.try_next() {
        println!("{:?}", result.top());
    }
    println!("reached end of file: {reached_end}");
    Ok(())
}
```

`analyze()` resolves to whether the analysis reached the end of the file. Starting a second analysis while one is running on the same analyzer fails with `SAError::AnalysisFailed`. Dropping the future before it resolves cancels the analysis; `SNAudioFileAnalyzer` then stays cancelled and later analyses report `false`, so create a new analyzer to start over.

The async API is **executor-agnostic** — it works with any async runtime (Tokio, async-std, smol, etc.). For streaming analysis, poll `AudioStreamAnalysisStream::next()` / `try_next()` and handle `AudioStreamAnalysisEvent::{Result, Error, Complete}` values. A stream capacity of zero is rejected with `SAError::InvalidArgument`.

## Pipeline composition

```text
screencapturekit-rs ──► system audio ──► soundanalysis ──► event timeline
                                                             │
                                                             ▼
                                                    speech ──► transcript
                                                             │
                                                             ▼
                                                    naturallanguage ──► entities
                                                             │
                                                             ▼
                                                    foundation-models
                                                    ("summarise the meeting,
                                                     flag the cough at 3:42")
```

Pairs naturally with [`screencapturekit`](https://github.com/doom-fish/screencapturekit-rs) (system audio capture) and [`speech`](https://github.com/doom-fish/speech-rs) for full audio-understanding pipelines.

## Roadmap

- [x] File-based classification (`SNAudioFileAnalyzer`)
- [x] Request tuning (`overlapFactor`, `windowDuration`, `windowDurationConstraint`)
- [x] Built-in classifier metadata (`knownClassifications`, `ClassifierIdentifier::Version1`)
- [x] Custom Core ML request creation (`SNClassifySoundRequest(mlModel:)`)
- [x] File analyzer request management (`add/remove/removeAll`, sync + completion-handler analysis, cancel)
- [x] Stream analyzer request management (`add/remove/removeAll`, raw PCM `analyzeAudioBuffer`, `completeAnalysis`)
- [x] Results observing callbacks and `ClassificationResult::classification_for_identifier`
- [x] High-level microphone convenience (`start_live_classification`)

## License

Licensed under either of [Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT) at your option.
