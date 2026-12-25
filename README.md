# AI Speech Evaluation Portfolio

I compared 2 pairs of text-to-speech (TTS) samples (4 samples) that I generated myself against the same criteria, and wrote down why I picked one sample over the other.

All audio samples were created for this project. No company materials or internal task recordings were used.

## Problem / Task

Two TTS samples of the same text can sound different in naturalness, pronunciation, and tone. The task was to listen to both samples, compare them against fixed criteria, pick the better one, and write a reason that another reviewer can check.

## Method

1. Generated two TTS samples from the same text for each example.
2. Listened to both samples and compared them criterion by criterion.
3. Picked the better sample and wrote the reason.

### Rubric

This rubric is the framework I listen against. The 1, 3, and 5 anchors describe what weak, mixed, and strong samples sound like. The example results below are qualitative comparisons; I did not record numeric scores for these practice samples, so none are shown.

| Criterion | What I listen for | 1 | 3 | 5 |
|---|---|---|---|---|
| Naturalness | Pacing, pauses, and intonation sound like a person speaking | Flat or robotic pacing, pauses in wrong places | Mostly natural, some stiff phrases | Natural pacing and intonation throughout |
| Pronunciation | Words are said correctly and clearly | Words mispronounced or unclear | Most words clear, a few errors | Every word clear and correct |
| Audio quality | Noise, distortion, and volume problems | Heavy noise or distortion | Minor noise, speech still clear | Clean audio, no audible defects |
| Contextual fit | Tone and emotion match the text and situation | Tone does not match the situation | Tone partly matches | Tone matches the situation throughout |

### Rationale Format

For each pair I write the rationale in this format:

```text
Pair: [example name]
Better sample: [A or B]
Naturalness: [what I heard in A vs B]
Pronunciation: [what I heard in A vs B]
Audio quality: [what I heard in A vs B]
Contextual fit: [what I heard in A vs B]
Reason: [one or two sentences naming the deciding difference]
```

## Results (qualitative)

### Example 1: Professional Meeting

Test text:

> Good morning! Thank you for joining today's meeting. I'll explain the three main points, then we can discuss the next steps.

- **Sample A:** [Listen to Sample A](samples/example-01/sample-a.mp3)
- **Sample B:** [Listen to Sample B](samples/example-01/sample-b.mp3)

What I heard:

- Sample A sounded more natural, with a clear and steady speaking pace.
- Sample B sounded slower and more robotic, which made it less engaging.
- Both samples were understandable and did not have major pronunciation errors.
- Sample A fit the professional meeting context better.

**Better sample: A.** Sample A sounded more natural and fit the professional meeting context better.

### Example 2: Customer Service Response

Test text:

> I'm sorry for the inconvenience. I understand your concern, and I'll help you resolve this issue as quickly as possible.

- **Sample A:** [Listen to Sample A](samples/example-02/sample-a.mp3)
- **Sample B:** [Listen to Sample B](samples/example-02/sample-b.mp3)

What I heard:

- Sample A sounded clear, friendly, and professional.
- Sample B sounded flatter and less emotionally appropriate for an apology.
- Both samples were understandable and had acceptable pronunciation.
- Sample A matched the customer service context better.

**Better sample: A.** Sample A sounded clearer and matched the customer service context better.

## Limitations

- This is a small practice project: 2 pairs, 4 samples. It shows how I compare samples and write reasons. It does not measure any TTS system.
- The samples use English text that I generated myself. My paid evaluation work is Indonesian TTS.
- I compared and checked the samples myself, so there was no second evaluator to compare against.

## Tools

- TTSMaker
- Audacity
- GitHub

## Contact

Fajar Irianto — GitHub: https://github.com/FajarIrnt | LinkedIn: https://www.linkedin.com/in/fajar-irianto-1a790a349
