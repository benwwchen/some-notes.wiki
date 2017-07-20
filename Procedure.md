# 1. Data Preperation
## hkust
1. File list (train|test/sph.flist)
2. Transcriptions
  1. Collect
  2. Normalization and Segmentation
  3. Delete corrupted data
  4. Make segment files from transcript (segments, sph.scp)
    ```
    segments file format is: utt-id side-id start-time end-time,
    e.g.: sw02001-A_000098-001156 sw02001-A 0.98 11.56
    ```
  5. wav.scp (Map utt-id to file)
  6. reco2file\_and_channel (sw02001-A  sw02001 A)
  7. utt2spk, spk2utt

## wsj
* text

  ```
  utt_id    WORD1 WORD2 WORD3 WORD4 ...
  ```
* segments

  ```
  utt_id    file_id    start_time    end_time
  ```
* wav.scp (may need convertion on the fly)

  ```
  file_id    path/file
  ```
* utt2spk

  ```
  utt_id    spkr
  ```
* spk2utt

  (can be generated with `utils/fix_data_dir.sh data/train`)

  ```
  spkr    utt_id1 utt_id2 utt_id3
  ```


# 2. Dictionay Preperation
## hkust

1. Extract full vocabulary from generated 'text'
2. Split into English and Chinese
3. CMUdict
  
  1. Strip stress and pronunciation variant markers from cmudict
  2. Search for OOV words
4. Setup g2p and generate oov lexicon
  1. Dowload pre-trained Sequitur G2P model
  2. Prepare pronunciations for OOV words with the g2p model
5. cmu phoneme to pinyin phoneme
  ```
  
  ```


## wsj
    # [in data/local/dict/ ]
    # lexicon.txt
    # extra_questions.txt
    # nonsilence_phones.txt
    # optional_silence.txt
    # silence_phones.txt 
    
1. Get CMUdict
2. Dict Prep
  1. silence_phones.txt (literals, one per line)
  2. nonsilence_phones.txt (each line is a list of phones that correspond really to the same base phone.)
  3. extra_questions.txt (stress markings or tone markings)
  4. lexicon.txt (the lexicon need to be reduced to only the words present in the corpus)
  5. (optional, replaces lexicon.txt) lexiconp.txt (has the pronunciation probability as the second field)
  
  
# 3. Extract MFCC features

# 4. Train monophone models

# 5. Align audio with the acoustic models

# 6. Train triphone models

# 7. Re-align audio with the acoustic models & re-train triphone models

repeat the previous 2 steps with additional triphone training algorithms (delta+delta-delta training, LDA-MLLT, and SAT) for more refined models. The alignment algorithms include speaker independent alignments and FMLLR.