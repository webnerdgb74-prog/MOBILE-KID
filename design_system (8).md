# M18 — Design System

## Palette (NO PINK: 0 #E11D48)
ink #090D16 · sunny #FACC15 · sky-pop #38BDF8 · amber-pop #EA580C · emerald-pop #059669 · cobalt-pop #2563EB · violet-pop #7E22CE · light-primary #0037B0 · light-error #BA1A1A

## Componenti
- **Consent card**: cartoon-shadow rounded-xl, icon 44px + title/desc + checkbox 24px + footer with status badge + timestamp
- **Status badge**: emerald "Concesso" / amber "Richiesto" / surface "Non concesso"
- **Header badge**: count X/8, emerald when ≥1, amber when 0
- **Audit log**: max-h-64 scrollable, row = label + date+version + Concesso/Revocato
- **Export button**: emerald with download icon
- **Info banner**: sky-pop with shield_lock icon

## Required indicator
- Asterisk `*` in amber after label
- Toggle disabled when checked (can't revoke data_processing)
