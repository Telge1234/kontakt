# Kontakt Seite für Shopify

Eine professionelle, responsive Kontakt-Seite für Shopify, die sich am Design der bestehenden "Über uns"-Seite von Luada orientiert.

## 📋 Übersicht

Diese Kontakt-Seite bietet eine vollständige Lösung für Kundenanfragen und Kontaktmöglichkeiten in Shopify Stores. Sie ist optimiert für SEO, Performance und Conversion.

## 🚀 Features

### ✅ Implementierte Funktionen
- **Responsive Design** - Funktioniert perfekt auf allen Geräten
- **SEO-optimiert** - Structured Data und Meta Tags
- **Multiple Kontaktmöglichkeiten** - Telefon, E-Mail, Chat, WhatsApp
- **Klaviyo-Integration vorbereitet** - Platzhalter für Kontaktformular
- **Animations & Interaktivität** - Smooth Scrolling und Hover-Effekte
- **Unternehmensinformationen** - Öffnungszeiten, Adresse, rechtliche Infos
- **Social Media Integration** - Links zu allen wichtigen Plattformen
- **FAQ-Verweise** - Schnelle Links zu häufigen Fragen

### 🎨 Design Features
- Konsistenter Look mit der "Über uns"-Seite
- Moderne Gradients und Schatten
- Intuitive Icon-Verwendung
- Klare Informationsstruktur
- Accessibility-optimiert

## 📁 Dateien

### `kontakt.liquid`
Haupttemplate für die Kontakt-Seite mit:
- Hero Section mit anpassbarem Inhalt
- Kontaktmöglichkeiten Grid
- Klaviyo Formular Platzhalter
- Unternehmensinformationen
- Social Media Links
- SEO und Schema.org Integration

### `kontakt.css`
Vollständige Stylesheet mit:
- Responsive Design für alle Bildschirmgrößen
- Animations und Transitions
- Dark Mode Support (optional)
- Print Styles
- Performance Optimierungen

## 🛠️ Installation in Shopify

### 1. Dateien hochladen
```
/templates/page.kontakt.liquid -> kontakt.liquid
/assets/kontakt.css -> kontakt.css
```

### 2. Neue Seite erstellen
1. Shopify Admin → Online Store → Seiten
2. "Seite hinzufügen"
3. Titel: "Kontakt"
4. Template: "page.kontakt"
5. Inhalt und Metafelder konfigurieren

## 🔧 Konfiguration

### Metafelder (Custom Fields)

#### Hero Section
- `hero_subtitle` - Untertitel im Hero Bereich
- `hero_image` - Hero Bild (optional)
- `hero_image_alt` - Alt Text für Hero Bild

#### Kontaktdaten
- `email` - E-Mail Adresse (Standard: kontakt@luada.de)
- `whatsapp_number` - WhatsApp Nummer (optional)
- `callback_url` - URL für Rückruf-Seite
- `livechat_url` - URL für Live Chat

#### Adressdaten
- `street_address` - Straße und Hausnummer
- `postal_code` - Postleitzahl
- `city` - Stadt
- `country` - Land (Standard: Deutschland)

#### Rechtliche Informationen
- `company_registration` - Handelsregistereintrag
- `vat_number` - USt-IdNr.
- `tax_number` - Steuernummer

#### FAQ Links
- `faq_main_url` - Haupt-FAQ Seite
- `faq_shipping_url` - Versand FAQ
- `faq_returns_url` - Rückgabe FAQ  
- `faq_payment_url` - Zahlung FAQ

#### Social Media
- `show_social_media` - Social Media Sektion anzeigen (true/false)
- `facebook_url` - Facebook Profil URL
- `instagram_url` - Instagram Profil URL
- `youtube_url` - YouTube Kanal URL
- `tiktok_url` - TikTok Profil URL

#### Öffnungszeiten
- `opening_hours` - HTML für Öffnungszeiten (optional, verwendet Standard wenn leer)

### Beispiel Metafeld-Konfiguration
```liquid
<!-- In Shopify Metafields -->
hero_subtitle: "Wir sind für Sie da - kontaktieren Sie uns!"
email: "kontakt@luada.de"
whatsapp_number: "+49 152 12345678"
street_address: "Musterstraße 123"
postal_code: "48529"
city: "Nordhorn"
show_social_media: true
facebook_url: "https://facebook.com/luada"
instagram_url: "https://instagram.com/luada"
```

## 📝 Klaviyo Integration

### Vorbereitung
Der Platzhalter für das Klaviyo Kontaktformular befindet sich in der `.contact-form-container`:

```liquid
<!-- Ersetzen Sie diesen Kommentar mit Ihrem Klaviyo Code -->
{% comment %}
KLAVIYO FORMULAR INTEGRATION
{% endcomment %}
```

### Integration Steps
1. **Klaviyo Form erstellen**
   - Login in Klaviyo Dashboard
   - Neue Form erstellen (Contact Form)
   - Design anpassen

2. **Embed Code erhalten**
   ```liquid
   <!-- Beispiel Klaviyo Integration -->
   <div class="klaviyo-form-[FORM-ID]"></div>
   <script async type="text/javascript" src="https://static.klaviyo.com/onsite/js/klaviyo.js?company_id=[COMPANY-ID]"></script>
   ```

3. **Code einsetzen**
   - Fallback Form HTML entfernen
   - Klaviyo Code in `.contact-form-container` einfügen

### Empfohlene Formularfelder
- ✅ Vorname und Nachname
- ✅ E-Mail-Adresse* (Pflichtfeld)
- ✅ Telefonnummer (optional)
- ✅ Betreff/Thema (Dropdown)
- ✅ Nachricht* (Pflichtfeld)
- ✅ Datenschutz-Checkbox* (Pflichtfeld)

## 🎯 Inhaltsempfehlungen

### Was gehört auf eine Kontakt-Seite?

#### ✅ Muss-Have Inhalte
1. **Direkte Kontaktmöglichkeiten**
   - Telefonnummer mit Erreichbarkeit
   - E-Mail-Adresse
   - Kontaktformular

2. **Geschäftsinformationen**
   - Öffnungszeiten
   - Adresse (falls relevant)
   - Rechtliche Angaben

3. **Support-Optionen**
   - FAQ Links
   - Live Chat (wenn verfügbar)
   - WhatsApp Business (wenn verwendet)

#### 🌟 Nice-to-Have Inhalte
1. **Alternative Kontaktwege**
   - Social Media Links
   - Rückruf-Service
   - Video-Chat Option

2. **Erwartungsmanagement**
   - Antwortzeiten
   - Support-Level
   - Eskalationswege

3. **Self-Service Optionen**
   - Wissensdatenbank Links
   - Video Tutorials
   - Downloads (Anleitungen, etc.)

### Themen-Kategorien für Anfragen
- 🛍️ **Produktberatung** - Hilfe bei Produktauswahl
- 📦 **Versand & Lieferung** - Lieferzeiten, Tracking, etc.
- 🔄 **Rückgabe & Umtausch** - Retourenabwicklung
- 💳 **Zahlung & Rechnung** - Zahlungsprobleme, Rechnungen
- 🔧 **Technischer Support** - Produktprobleme, Hilfe
- 🎁 **Großbestellungen** - B2B Anfragen, Mengenrabatte

## 📱 Mobile Optimierung

Die Seite ist vollständig responsive und optimiert für:
- **Smartphones** (320px - 768px)
- **Tablets** (768px - 1024px)  
- **Desktop** (1024px+)

### Mobile Features
- Touch-optimierte Buttons
- Große Klickflächen für Telefonnummern
- Swipe-freundliche Navigation
- Optimierte Formularfelder

## 🚀 Performance

### Optimierungen
- **Lazy Loading** für Bilder
- **CSS Minification** bereit
- **Reduced Motion** Support
- **Will-change** Optimierungen

### Ladezeit-Tipps
1. Bilder in WebP Format verwenden
2. CSS über Asset Pipeline laden
3. JavaScript am Ende laden
4. Critical CSS inline verwenden

## 🔍 SEO Features

### Schema.org Integration
- ContactPage Schema
- Organization Schema  
- ContactPoint Schema
- PostalAddress Schema

### Meta Tags
- Optimierte Title Tags
- Meta Descriptions
- Open Graph Tags (erweiterbar)

## 🎨 Anpassungen

### Farben ändern
Haupt-Gradient in CSS anpassen:
```css
/* Aktuell: Blau-Lila Gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Alternative Optionen */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); /* Blau-Lila */
background: linear-gradient(135deg, #ff6b6b 0%, #ee5a24 100%); /* Rot-Orange */
background: linear-gradient(135deg, #00b894 0%, #00a085 100%); /* Grün */
```

### Schriftarten anpassen
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
```

### Animation deaktivieren
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
  }
}
```

## 🔧 Wartung & Updates

### Regelmäßige Checks
- [ ] Kontaktdaten aktuell?
- [ ] Öffnungszeiten korrekt?
- [ ] Links funktional?
- [ ] Formular empfängt E-Mails?

### Analytics Tracking
Events für Tracking sind vorbereitet:
- Telefonanrufe (`phone_call`)
- E-Mail Klicks (`email_click`)
- Formular Submissions (via Klaviyo)

## 🆘 Support & Troubleshooting

### Häufige Probleme

**Formular funktioniert nicht:**
- Klaviyo Integration prüfen
- Company ID und Form ID korrekt?
- JavaScript Fehler in Console?

**Styling passt nicht:**
- CSS Datei korrekt verlinkt?
- Cache geleert?
- Spezifität von CSS Rules prüfen

**Mobile Layout kaputt:**
- Viewport Meta Tag vorhanden?
- CSS Media Queries aktiv?
- Flex/Grid Support im Browser?

### Browser Support
- ✅ Chrome (ab Version 60)
- ✅ Firefox (ab Version 55)  
- ✅ Safari (ab Version 11)
- ✅ Edge (ab Version 16)
- ⚠️ Internet Explorer (nicht optimal)

## 📞 Kontakt für diese Vorlage

Bei Fragen zur Implementierung oder Anpassungen:
- Dokumentation vollständig lesen
- Browser Console auf Fehler prüfen
- Shopify Theme Inspector verwenden
- Klaviyo Support für Form-Integration

---

**Version:** 1.0  
**Zuletzt aktualisiert:** Oktober 2025  
**Kompatibilität:** Shopify 2.0 Themes  
**Browser Support:** Moderne Browser (IE11+ mit Fallbacks)**