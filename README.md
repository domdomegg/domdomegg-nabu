# domdomegg-nabu

A drop-in replacement for the stock "Okay Nabu" wake word on the Home Assistant Voice PE. It hears you much more often in real use, for about the same number of false wakes.

[Compare it with the stock one in your browser](https://adamjones.me/wake-word-tester/).

## Install it

### Option 1 (recommended): Wake word library

You need Home Assistant 2026.12 or later.

1. Install [Wake word library](https://github.com/domdomegg/wake-word-library).
2. Pick **Okay Nabu (improved by domdomegg)**.

### Option 2: ESPHome

You need your Voice PE in [ESPHome Device Builder](https://github.com/esphome/device-builder) ([how to set it up](https://esphome.io/install/getting-started/)).

1. Edit your Voice PE and add this at the end:

   ```yaml
   micro_wake_word:
     models:
       - model: github://domdomegg/domdomegg-nabu/custom_wake_words/domdomegg_nabu.json@20241226.3+domdomegg.1
         id: domdomegg_nabu
   ```

2. Select **Install**, then **Wirelessly**.
3. In Home Assistant, open the Voice PE's page and set **Wake word** to **Okay Nabu (improved by domdomegg)**. The stock one stays in the list, so you can switch back at any time.

## How it compares

Share of wake words caught on a Voice PE at home, from **one person whose voice was never used in training**:

| | Stock | domdomegg-nabu |
|---|---|---|
| Real everyday wakes (66) | 38% | **65%** |
| Read-out commands (514) | 26% | **77%** |

Both models were set to the same false wake rate: one every 2 hours of non-stop public speech, which is much more talking than most homes have.

The suggested cutoff is 0.8. At that setting it wakes by mistake about once every 3 hours in the same speech test.

## How it was made

1. **Starting point:** the stock `okay_nabu` model (20241226.3) by Kevin Ahrendt.
2. **Five models trained on volunteers:** English clips from the public [Wake Word Collective](https://huggingface.co/datasets/rhasspy/okay-nabu) set, with computer-generated phrases that sound similar and volunteers saying other things.
3. **Models trained on my home dataset:** 1,000 phrases recorded on two Voice PEs, with background noise and echo from public sets and my home.
4. **Averaged:** all of these, with about 44% of the weight on the home dataset models, then mixed half and half with stock.

The clips were checked with 1,152 hand labels and a model trained on them.

## Versions

This is `20241226.3+domdomegg.1`: the first version made from stock `20241226.3`.

## Licence

Apache-2.0.
