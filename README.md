# remarkable-apps

App e strumenti per il tablet reMarkable.

## Struttura

- `mac-tools/` — script e tool che girano sul Mac e parlano col tablet (SSH/USB): backup, caricamento libri, template, sync.
- `tablet-apps/` — app che girano direttamente sul reMarkable (Qt/QML, C++, ecc.).

## Collegamento al tablet

Con il reMarkable collegato via USB, il tablet è raggiungibile a `10.11.99.1`:

```bash
ssh root@10.11.99.1
```

La password SSH si trova sul tablet in *Impostazioni → Aiuto → Informazioni su → Copyright e licenze*.
