# radio-list

Lista z linkami do internetowych stacji radiowych, używana m.in. w bocie Discord.

Aktualnie lista zawiera 138 stacji: 71 polskich i 67 zagranicznych.

## Format

Plik `radio-list.json` to tablica obiektów z polami `name` i `url`:

```json
[
    { "name": "VOX FM", "url": "https://ic2.smcdn.pl/3990-1.mp3" }
]
```

## Zasady listy

- wyłącznie bezpośrednie linki do strumienia MP3/AAC, bez stron HTML, playlist `.m3u`/`.pls` i HLS `.m3u8`,
- każdy link zweryfikowany automatycznie: finalny `Content-Type` audio (`audio/mpeg`, `audio/aac` lub `audio/aacp`) i faktyczny przepływ danych,
- ostatnia weryfikacja: 29.12.2026.

Stacje, których oficjalne strumienie są dostępne tylko jako HLS (np. BBC Radio 1/2/6 Music) albo które blokowały połączenia z sieci weryfikującej (np. Polskie Radio, Radio France), celowo nie zostały dodane.
