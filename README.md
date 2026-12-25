# igrica-augmentirane-realnosti-za-djecu

**Dino lov**: igra proširene stvarnosti za djecu. Crtani 3D dinosauri pojave se u sobi kroz kameru telefona.

| Igra | Za koga | Kamera |
|---|---|---|
| Nađi dinosaure | od 4 godine | stražnja |
| Gladni dinosauri | od 4 godine | stražnja |
| Meteorska kiša | od 7 godina | stražnja |
| Dino orkestar | od 7 godina | stražnja |
| Jaja s neba | zajedno | prednja |
| Pleši pa kip! | zajedno | prednja |

## Pokretanje

Cijela igra je u datoteci `index.html`, zajedno s bibliotekom three.js 0.128.0 (MIT). Nema instalacije ni izgradnje.

Preglednik daje kameru i senzore pokreta samo stranicama na `https://` adresi ili na `localhost`. Za probu na računalu:

```bash
python3 -m http.server 8000
```

Zatim otvorite `http://localhost:8000`. Bez kamere igra se odvija u nacrtanoj dolini, a pogled se okreće povlačenjem prsta.
