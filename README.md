# Deep Music Generator

Bu proje, derin öğrenme kullanarak MIDI tabanlı müzik üretimi yapan bir Python uygulamasıdır. Projede **TensorFlow**, **PrettyMIDI** ve **Fluidsynth** kullanılarak müzik notaları çıkarılır, LSTM tabanlı model ile öğrenilir ve yeni notalar üretilir.

## Özellikler
- MIDI dosyalarından notaları çıkarma ve zamanlama analizi.
- Notaları veri çerçevesine dönüştürme ve eğitim için hazırlama.
- Bidirectional LSTM tabanlı müzik üretim modeli.
- Eğitim sonrası yeni müzik notaları üretme ve MIDI dosyasına kaydetme.
- Üretilen ve gerçek notaları karşılaştırmak için görselleştirmeler.

## Kurulum
1. Depoyu klonlayın:
    ```bash
    git clone https://github.com/kullanici_adiniz/deep-music-generator.git
    cd deep-music-generator
    ```
2. Gerekli kütüphaneleri yükleyin:
    ```bash
    sudo apt install -y fluidsynth
    pip install --upgrade pyfluidsynth
    pip install pretty_midi tensorflow seaborn pandas matplotlib
    ```

## Kullanım
1. `data/maestro-v2.0.0` dizinine MIDI dosyalarını indirmek için:
    ```python
    dataset_path = fetch_data()
    ```
2. Örnek bir MIDI dosyasından notaları çıkarın ve görselleştirin:
    ```python
    extracted_notes = midi_to_dataframe(midi_files[0])
    plot_note_timing_distribution(extracted_notes)
    ```
3. Modeli eğitmek için:
    ```python
    music_model = build_music_model(sequence_length, vocab_size)
    configure_model(music_model, loss_weights, learning_rate)
    training_history = train_music_model(music_model, training_dataset, epochs, training_callbacks)
    ```
4. Yeni müzik notaları oluşturun:
    ```python
    generated_notes_df = generate_music_notes(music_model, sample_input_notes, sequence_length, num_notes_to_generate)
    ```
5. MIDI dosyası olarak kaydedin ve çalın:
    ```python
    output_midi_data = dataframe_to_midi(generated_notes_df, output_file='output.mid', instrument_name=instrument_name)
    ```
