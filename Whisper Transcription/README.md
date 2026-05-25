<font size=64px>Whisper Transcription</font>


## Usage

## Whisper Transcription Pipeline

To transcribe audio samples, the model has to be used alongside a `WhisperProcessor`. (Source: https://huggingface.co/openai/whisper-small)

### Role of WhisperProcessor

The `WhisperProcessor` is used to:

- **Pre-process** the audio inputs (converting them to log-Mel spectrograms for the model)
- **Post-process** the model outputs (converting them from tokens to text)

---

## Context Tokens

The model is informed of which task to perform (transcription or translation) by passing the appropriate **context tokens**.

These tokens are provided to the decoder at the start of the decoding process, in the following order:

1. The transcription always starts with the `<|startoftranscript|>` token  
2. The second token is the **language token** (e.g., `<|en|>` for English)  
3. The third token is the **task token**, which can be:
   - `<|transcribe|>` for speech recognition  
   - `<|translate|>` for speech translation  
4. Optionally, a `<|notimestamps|>` token is added if timestamp prediction is not required  

### Example

A typical sequence of context tokens:
```
<|startoftranscript|> <|en|> <|transcribe|> <|notimestamps|>
```

This tells the model to:

- Decode in **English**
- Perform **speech recognition**
- **Not** predict timestamps

---

## Forced vs Unforced Tokens

- **Forced tokens**:  
  The model is explicitly made to predict each token at each position.  
  → Allows control over output language and task.

- **Unforced tokens**:  
  The model automatically predicts the output language and task.

---

## Setting Context Tokens

You can configure the context tokens as follows:

```python
model.config.forced_decoder_ids = WhisperProcessor.get_decoder_prompt_ids(
    language="english",
    task="transcribe"
)
```
This forces the model to:

Use English
Perform speech recognition


## Source

- https://huggingface.co/openai/whisper-small