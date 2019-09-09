Here are some examples of configurations in v4

Notes:
- the exact plaintext that we want to read depends on the span, so tools can only specify the corpus directory as the plaintext; e.g., `suc/123/span` might contain spans like this:
  - `567-876` -- corresponding to the text between positions 567-876 in `suc/123/@text`
  - `567-124:20` -- corresponding to the text from position 567 in `suc/123/@text` to position 20 in `suc/124/@text`
  - `122:997-34` -- corresponding to the text from position 997 in `suc/122/@text` to position 34 in `suc/123/@text`
  - `122:997-124:20` -- corresponding to the text from position 997 in `suc/122/@text` to position 20 in `suc/124/@text`

- spans can be discontinuous; e.g., `suc/123/span` might contain spans like this:
  - `567-876,882-893` -- corresponding to the (discontinuous) text between positions 567-876 and 882-893 in `suc/123/@text`
  - `122:997-34,567-124:20` -- corresponding to the (discontinuous) text from position 997 in `suc/122/@text` to position 34 in `suc/123/@text`, and from position 567 in `suc/123/@text` to position 20 in `suc/124/@text`

- the input data (IN) can have defaults
  - e.g., if IN is specified as
    - `{corpus}/{NNN}/s/span`
  - then this can be the chosen default:
    - `{corpus}/{NNN}/s/span.punkt0123`
  - the defaults are decided in a configuration file which can be corpus-specific or site-specific; like this

    ```
    [DEFAULT]
    {corpus}/{NNN}/s/span = {corpus}/{NNN}/s/span.punkt0123
    ```

### Sentence segmentation

- Python module: `sparv.segment`
- Python file: `sparv/segment.py`
- Config file: `sparv/segment.config`

```
[IN]
{para} = {corpus}/{NNN}/p/span

[OUT]
{sent} = {corpus}/{NNN}/s/span.{model}

[COMMAND]
python sparv.segment --text {corpus} --chunk {para} --out {sent} --segmenter punkt-sentence --model {model}
```

### Word tokenisation

```
IN:
  - {sent} = {corpus}/{NNN}/s/span
OUT:
  - {word} = {corpus}/{NNN}/w/span.{model}
COMMAND:
  - python sparv.segment --text {corpus} --chunk {sent} --out {word} --segmenter punkt-token --model {model}
```

### Enumerate tokens

- IN:
  - `{word} = {corpus}/{NNN}/w/span`
- OUT:
  - `{n} = {corpus}/{NNN}/w/n`

### Lemmatisation

- IN:
  `{word} = {corpus}/{NNN}/w/span`
- OPTIONAL:
  `{sent} = {corpus}/{NNN}/s/span`
- OUT: 
  `{lemgram} = {corpus}/{NNN}/w/lemgram`
- COMMAND:
  `python sparv.lemgram --text {corpus} --sent {sent} --word {word} --out {lemgram}`

### POS-tagging
 
- IN:
  - `{word} = {corpus}/{NNN}/w/span`
- OPTIONAL:
  - `{sent} = {corpus}/{NNN}/s/span`
- OUT:
  - `{pos} = {corpus}/{NNN}/w/pos.{model}`
  - `{msd} = {corpus}/{NNN}/w/msd.{model}`
COMMAND:
  - `python sparv.hunpos --text {corpus} --sent {sent} --word {word} --out {pos} --model {model}`

### Dependency parsing

- IN:
  - {word} = {corpus}/{NNN}/w/span 
- OPTIONAL:
  - `{sent} = {corpus}/{NNN}/s/span`
  - `{lemma}= {corpus}/{NNN}/w/lemgram`
  - `{pos}= {corpus}/{NNN}/w/pos`
  - `{msd}= {corpus}/{NNN}/w/msd`
- OUT:
  - `{head} = {corpus}/{NNN}/w/head.{model}`
  - `{deprel} = {corpus}/{NNN}/w/deprel.{model}`

### Constituency parsing

- IN
  - `{word} = {corpus}/{NNN}/w/span`
- OPTIONAL:
  - `{sent} = {corpus}/{NNN}/s/span`
  - `{lemma}= {corpus}/{NNN}/w/lemgram`
  - `{pos}= {corpus}/{NNN}/w/pos`
  - `{msd}= {corpus}/{NNN}/w/msd`
- OUT:
  - `{phr} = {corpus}/{NNN}/phr/span.{model}`
  - `{label} = {corpus}/{NNN}/phr/label.{model}`

### Sentence alignment

- IN
  - `{text-a} = {corpus}.{a}`
  - `{text-b} = {corpus}.{b}`
  - `{word-a} = {corpus}.{a}/{NNN}/w/span`
  - `{word-b} = {corpus}.{b}/{NNN}/w/span`
- OUT
  - `{align-a}= {corpus}.{a}/{NNN}/w/align.{b}`
  - `{align-b}= {corpus}.{b}/{NNN}/w/align.{a}`
