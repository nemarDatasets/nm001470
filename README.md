[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001470-blue)](https://doi.org/10.82901/nemar.nm001470)

# The Role of Anterior Nuclei of the Thalamus: a Subcortical Gate in Memory Processing. An Intracerebral Recording Study

## What this dataset is

BIDS (raw) iEEG dataset: The Role of Anterior Nuclei of the Thalamus: a Subcortical Gate in Memory Processing. An Intracerebral Recording Study. This deposit contains 6 participant(s); 24 iEEG recording(s); task(s): verbalenc, verbalrec, visualenc, visualrec. Source record: https://figshare.com/articles/dataset/1579238.
NEMAR BIDS release of figshare record 10.6084/m9.figshare.1579238.v1. The record is openly released under CC-BY-4.0 (figshare licence field: "CC BY 4.0").


## Citation and contact

Klára Štillová, Pavel Jurák, Jan Chládek, Jan Chrastina, Josef Halámek, Martina Bočková, Silvie Goldemundová, Ivo Říha, Ivan Rektor. "The Role of Anterior Nuclei of the Thalamus: a Subcortical Gate in Memory Processing. An Intracerebral Recording Study". https://figshare.com/articles/dataset/1579238. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source and licence
- figshare: Klára Štillová, "The Role of Anterior Nuclei of the Thalamus: a Subcortical Gate in Memory Processing. An
  Intracerebral Recording Study" (2015), doi:10.6084/m9.figshare.1579238.v1. Licence field of the record: "CC BY 4.0".
- Paper: Štillová K, Jurák P, Chládek J, Chrastina J, Halámek J, Bočková M, Goldemundová S, Říha I, Rektor I, PLoS One 2015,
  doi:10.1371/journal.pone.0140778 (St. Anne's University Hospital / CEITEC, Brno).

## Contents
- 6 patients (`sub-0N` = release `Pat.N`), 24 continuous recordings, 2.1560 h in total. One recording per
  patient and task block: `visualenc` / `visualrec` (visual memory, encoding / recognition) and `verbalenc` / `verbalrec`
  (verbal memory with auditory words, encoding / recognition). The release names recognition blocks with `-rec`.
- Patients 1-3: bilateral DBS leads in the anterior nuclei of the thalamus (channel type DBS; `L0`-`L3` left, `P0`-`P3`
  or `R0`-`R3` right; `P` = Czech "pravý", right). Patients 4-6: depth (SEEG) contacts as labelled in the release (`B'2`,
  `C3`, ...; the release writes the prime as ´, here as '). Each recording has one stimulus trigger channel as released
  (`EVT` or `Foto`, type TRIG).
- Sampling rates as in the release (EEG.srate: 1000 Hz or 5000 Hz for patients 1-3, written with the release's exact
  floating-point values, and 1024 Hz for patients 4-6).
- Values: exactly the release float32 values (BrainVision IEEE_FLOAT_32, every recording read back and compared). Units,
  reference and any filtering are not stated in the release (`n/a`); see the paper. `PowerLineFrequency` 50 (Czech site).
- `events.tsv`: one `trigger` row per run of trigger-channel samples that differ from the channel's most common value (onset,
  duration, the most deviant value of the run). The meaning of the trigger values (stimulus types) is not documented in the
  release; see the paper for the task design.
- No electrode coordinates, demographic data or behavioural responses are in the release (electrodes.tsv x, y, z = n/a).
  MAT text-header creation day set to 01, data bytes identical).
- The figshare record describes event-related potentials; the files themselves hold the continuous task recordings
  (not averages), which is why this copy is a raw dataset.

## Ethics

St. Anne's University Hospital Ethics Committee (Brno, Czech Republic); written informed consent from all participants (doi:10.1371/journal.pone.0140778).

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: St. Anne's University Hospital Ethics Committee (Brno, Czech Republic); written informed consent from all participants (doi:10.1371/journal.pone.0140778)..

## At a glance

- 6 participant(s); task(s): verbalenc, verbalrec, visualenc, visualrec (conversion is preserving BIDS structure; details in Conversion below).

## Conversion

Converted to BIDS iEEG (`DatasetType`: `raw`) using dep1023e_conv.py preserving BIDS structure. Sidecar sampling frequency: 999.999952502551 Hz.

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (24 x .mat) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.
