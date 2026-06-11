# Generatore di Fatture Elettroniche FatturaPA

Genera automaticamente fatture elettroniche in formato **FatturaPA FPR12**, lo standard XML obbligatorio richiesto dall'Agenzia delle Entrate per la fatturazione B2B e verso la Pubblica Amministrazione italiana.

## Cosa fa

Lo script Python costruisce un documento XML conforme alle specifiche FatturaPA, includendo:
- Dati del cedente/prestatore (fornitore)
- Dati del cessionario/committente (cliente PA)
- Dati del documento (numero, data, importo, IVA)
- Validazione della struttura XML generata

## Come si usa

```bash
pip install lxml
python fattura_generator.py
```

L'output è un file `.xml` pronto per essere inviato al Sistema di Interscambio (SDI).

## Tecnologie

- `Python` — logica di generazione
- `lxml` / `xml.etree` — costruzione e validazione XML
- Standard FatturaPA FPR12 (Agenzia delle Entrate)

## Tag

`python` `xml` `fatturazione-elettronica` `fatturapa` `pubblica-amministrazione` `fpr12`
