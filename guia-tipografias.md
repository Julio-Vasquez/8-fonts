# Combinaciones con Poppins

Poppins para títulos; el texto cambia según la combinación.

---

## 1. Poppins + SF Mono

### Card

```html
<div class="card card--sfmono">
  <h1>Banca <span>simple.</span></h1>
  <p>Abre tu cuenta en minutos y revisa tus movimientos al instante. Saldo disponible: $1,250.00</p>
</div>
```

### CSS

```css
/* Poppins: https://fonts.google.com/specimen/Poppins */
/* SF Mono: https://developer.apple.com/fonts/
   No se puede alojar en el sitio (licencia de Apple).
   Se usa la que ya trae el dispositivo con ui-monospace.
   Apple (Safari / iPhone): SF Mono · Windows y Chrome/Firefox en Mac: Inter */
/* Inter (respaldo): https://fonts.google.com/specimen/Inter */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@500;600&family=Inter:wght@400&display=swap');

.card--sfmono h1 {
  font-family: 'Poppins', sans-serif;
  font-size: 28px;
  font-weight: 500;
  letter-spacing: -0.01em;
  line-height: 1.2;
  color: #6b6b6b;
}

.card--sfmono h1 span {
  font-weight: 600;
  color: #1a1a1a;
}

.card--sfmono p {
  font-family: ui-monospace, 'SF Mono', 'SFMono-Regular', 'Inter', system-ui, sans-serif;
  font-size: 14px;
  line-height: 1.65;
  color: #6b6b6b;
}
```

### Cuándo usarla

Sitios técnicos o para desarrolladores: docs, dashboards, portafolios de dev, paneles de datos. Mejor con texto corto; en sitios para clientes, usar la mono solo en cifras y saldos.

---

## 2. Poppins + Exo

### Card

```html
<div class="card card--exo">
  <h1>Banca <span>simple.</span></h1>
  <p>Abre tu cuenta en minutos y revisa tus movimientos al instante. Saldo disponible: $1,250.00</p>
</div>
```

### CSS

```css
/* Poppins: https://fonts.google.com/specimen/Poppins */
/* Exo:     https://fonts.google.com/specimen/Exo */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@500;600&family=Exo:wght@400&display=swap');

.card--exo h1 {
  font-family: 'Poppins', sans-serif;
  font-size: 28px;
  font-weight: 500;
  letter-spacing: -0.01em;
  line-height: 1.2;
  color: #6b6b6b;
}

.card--exo h1 span {
  font-weight: 600;
  color: #1a1a1a;
}

.card--exo p {
  font-family: 'Exo', system-ui, sans-serif;
  font-size: 15px;
  line-height: 1.65;
  color: #6b6b6b;
}
```

### Cuándo usarla

Marcas con aire tecnológico o futurista: startups tech, gaming, eventos, landing pages con poco texto. Tiene personalidad, pero es menos neutral y menos legible en bloques largos.

---

## 3. Poppins + Inter

### Card

```html
<div class="card card--inter">
  <h1>Banca <span>simple.</span></h1>
  <p>Abre tu cuenta en minutos y revisa tus movimientos al instante. Saldo disponible: $1,250.00</p>
</div>
```

### CSS

```css
/* Poppins: https://fonts.google.com/specimen/Poppins */
/* Inter:   https://fonts.google.com/specimen/Inter  ·  https://rsms.me/inter */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@500;600&family=Inter:wght@400&display=swap');

.card--inter h1 {
  font-family: 'Poppins', sans-serif;
  font-size: 28px;
  font-weight: 500;
  letter-spacing: -0.01em;
  line-height: 1.2;
  color: #6b6b6b;
}

.card--inter h1 span {
  font-weight: 600;
  color: #1a1a1a;
}

.card--inter p {
  font-family: 'Inter', system-ui, sans-serif;
  font-size: 15px;
  line-height: 1.65;
  color: #6b6b6b;
}
```

### Cuándo usarla

La opción segura para todo lo demás: sitios corporativos, banca, formularios, blogs, apps con mucho texto. La más legible y se ve igual en cualquier sistema.
