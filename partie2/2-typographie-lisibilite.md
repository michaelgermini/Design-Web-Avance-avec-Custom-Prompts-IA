# 📝 2.2 - Typographie et Lisibilité sur Écran

## L'Art des Lettres Numériques

*"La typographie est l'art de mettre en forme les idées. La bonne typographie est invisible, la mauvaise est partout."* - Anonymous

La typographie représente 95% du design d'une interface. C'est le véhicule principal de votre contenu, l'expression de votre marque, et le facteur déterminant de l'expérience utilisateur. À l'ère de l'IA, maîtriser la typographie vous permettra de créer des prompts plus précis et des designs plus expressifs.

### 🔤 Anatomie de la Lettre

#### 1. **Termes Fondamentaux**
```markdown
┌─────────────────────────────────────┐
│ Ascender line                       │
│                                     │
│          H h (haut)                 │
│          Cap line                   │
│          x x (milieu)               │
│          Base line                  │
│          p q g (bas)                │
│          Descender line             │
└─────────────────────────────────────┘
```

#### 2. **Métriques Typographiques**
```markdown
📏 Line height (interligne) : 1.4-1.6 optimal
📏 Letter spacing (approche) : -0.02 à +0.05em
📏 Word spacing : 0.25em standard
📏 Font size : 16px minimum pour accessibilité
```

### 📱 Lisibilité sur Écran : Défis Modernes

#### 1. **Pixels vs Impression**
```markdown
❌ Problèmes écran :
- Rendu variable selon device
- Luminosité et contraste variables
- Distance de lecture variable
- Fatigue oculaire

✅ Solutions :
- Fontes optimisées web (woff2)
- Anti-aliasing subpixel
- Contraste élevé
- Espacement généreux
```

#### 2. **Responsive Typography**
```css
/* Fluid typography */
h1 {
  font-size: clamp(24px, 5vw, 48px);
  line-height: 1.2;
}

body {
  font-size: clamp(14px, 2.5vw, 16px);
  line-height: 1.5;
}
```

#### 3. **Mobile Typography**
```markdown
📱 Contraintes mobile :
- Écran petit = texte plus grand
- Pouce lecture = espacement généreux
- Luminosité variable = contraste élevé

📐 Recommandations :
- Base : 16px minimum
- Line height : 1.6 minimum
- Letter spacing : +0.01em
- Touch targets : 44px minimum
```

### 🎨 Classifications Typographiques

#### 1. **Serif Fonts**
```markdown
📖 Avec empattements
Usage : Corps de texte long, élégance, tradition
Exemples :
- Times New Roman (classique)
- Georgia (écran optimisé)
- Playfair Display (display)
- Crimson Text (littéraire)

Psychologie : Confiance, autorité, tradition
```

#### 2. **Sans-Serif Fonts**
```markdown
📱 Sans empattements
Usage : Interface, lisibilité, modernité
Exemples :
- Helvetica (universel)
- Arial (système)
- Inter (design moderne)
- Roboto (Android)
- SF Pro (Apple)

Psychologie : Clarté, modernité, accessibilité
```

#### 3. **Monospace Fonts**
```markdown
⚙️ Largeur fixe
Usage : Code, data, technique
Exemples :
- JetBrains Mono
- Fira Code
- Consolas
- Monaco

Psychologie : Précision, technique, authenticité
```

#### 4. **Display Fonts**
```markdown
🎭 Décoratives
Usage : Titres, branding, impact
Exemples :
- Playfair Display
- Montserrat
- Poppins
- Nunito

Psychologie : Personnalité, créativité, distinction
```

### 📊 Hiérarchie Typographique

#### 1. **Échelle Typographique**
```markdown
🎯 H1 : 32-48px (2-3rem) - Titre principal
🎯 H2 : 24-32px (1.5-2rem) - Titre section
🎯 H3 : 20-24px (1.25-1.5rem) - Sous-titre
🎯 H4 : 16-20px (1-1.25rem) - Titre composant
🎯 Body : 16px (1rem) - Texte principal
🎯 Small : 14px (0.875rem) - Métadonnées
🎯 Caption : 12px (0.75rem) - Légendes
```

#### 2. **Poids Typographiques**
```markdown
100 - Thin (fin)
200 - Extra Light
300 - Light
400 - Regular (normal)
500 - Medium
600 - Semi Bold
700 - Bold (gras)
800 - Extra Bold
900 - Black (noir)
```

#### 3. **Style Typographique**
```markdown
Normal - Standard
Italic - Emphasis, distinction
Bold - Importance, action
Uppercase - Attention, autorité
Small caps - Élégance, formalité
```

### 🔬 Science de la Lisibilité

#### 1. **Recherche de Tinker (1963)**
```markdown
Facteurs de lisibilité :
1. Taille de police (16px minimum)
2. Line height (1.4-1.6 optimal)
3. Longueur de ligne (45-75 caractères)
4. Contraste (4.5:1 minimum)
5. Espacement des lettres
```

#### 2. **Formule de Lisibilité**
```markdown
L = 0.0588 × (caractères/mot) - 0.296 × (mots/phrase) - 15.8

Score :
- 90-100 : Très facile (5e année)
- 60-70 : Standard (13-15 ans)
- 30-50 : Difficile (université)
- 0-30 : Très difficile (doctorat)
```

#### 3. **Eye-Tracking Typography**
```markdown
📊 Patterns de lecture :
- F-pattern (web) : Horizontal → vertical → horizontal
- Z-pattern (landing pages) : Diagonale principale
- Center-pattern (mobile) : Centre d'abord
```

### 🎯 Web Fonts : Performance et Choix

#### 1. **Formats de Police**
```markdown
✅ WOFF2 : Meilleure compression (90% navigateurs)
✅ WOFF : Compression standard
✅ TTF : Support large mais plus lourd
❌ EOT : Obsolète (IE8-)
❌ SVG : Mobile ancien
```

#### 2. **Optimisation Performance**
```css
/* Font loading optimal */
@font-face {
  font-family: 'Inter';
  font-style: normal;
  font-weight: 400;
  font-display: swap; /* Affiche fallback puis swap */
  src: url('inter-400.woff2') format('woff2');
}

/* Preload critical fonts */
<link rel="preload" href="inter-400.woff2" as="font" type="font/woff2" crossorigin>
```

#### 3. **Fallback Strategy**
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### 📱 Typography Mobile-First

#### 1. **Contraintes Tactiles**
```markdown
📏 Minimum touch targets : 44px height
📏 Minimum font size : 16px
📏 Line height minimum : 1.4
📏 Character spacing : +0.01em
📏 Word spacing : +0.25em
```

#### 2. **Patterns Mobile**
```markdown
✅ Single column layout
✅ Short paragraphs (3-4 lignes)
✅ Bullet points over long sentences
✅ Clear headings every 200px scroll
```

#### 3. **Dark Mode Typography**
```css
:root {
  --text-primary: #1f2937;
  --text-secondary: #6b7280;
  --bg-primary: #ffffff;
}

@media (prefers-color-scheme: dark) {
  :root {
    --text-primary: #f9fafb;
    --text-secondary: #d1d5db;
    --bg-primary: #111827;
  }
}
```

### 🔧 Typography et Design System

#### 1. **Typography Tokens**
```css
:root {
  /* Font families */
  --font-primary: 'Inter', sans-serif;
  --font-secondary: 'Georgia', serif;
  --font-mono: 'JetBrains Mono', monospace;

  /* Font sizes */
  --text-xs: clamp(0.75rem, 2vw, 0.875rem);
  --text-sm: clamp(0.875rem, 2.5vw, 1rem);
  --text-base: clamp(1rem, 3vw, 1.125rem);
  --text-lg: clamp(1.125rem, 4vw, 1.25rem);
  --text-xl: clamp(1.25rem, 5vw, 1.5rem);

  /* Line heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;

  /* Font weights */
  --font-light: 300;
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
}
```

#### 2. **Component Typography**
```css
/* Headings */
h1, .text-display {
  font-family: var(--font-primary);
  font-size: var(--text-xl);
  font-weight: var(--font-bold);
  line-height: var(--leading-tight);
  letter-spacing: -0.025em;
}

h2, .text-heading {
  font-family: var(--font-primary);
  font-size: var(--text-lg);
  font-weight: var(--font-semibold);
  line-height: var(--leading-normal);
}

/* Body text */
p, .text-body {
  font-family: var(--font-primary);
  font-size: var(--text-base);
  font-weight: var(--font-normal);
  line-height: var(--leading-relaxed);
}
```

### 🎨 Prompts IA pour la Typographie

#### 1. **Analyse de Marque**
```markdown
"Analyse la typographie de [SITE/MARQUE]. Évalue :
- Famille de police et justification psychologique
- Hiérarchie visuelle (tailles, poids)
- Lisibilité (contraste, espacement)
- Cohérence avec l'identité de marque
- Suggestions d'amélioration mobile"
```

#### 2. **Recommandation de Fonts**
```markdown
"Recommande 3 combinaisons de polices pour [TYPE DE SITE] :
- Public cible : [DESCRIPTION]
- Ambiance : [AMBIANCE]
- Contraintes : Performance, accessibilité WCAG AA
- Usage : Titres, corps, interface

Pour chaque combo : Justification + exemple HTML"
```

#### 3. **Optimisation Responsive**
```markdown
"Optimise cette hiérarchie typographique pour mobile-first :
Titres actuels : H1 48px, H2 32px, Body 16px
Contraintes : 320px minimum, lisibilité tactile
Propose : Tailles clamp(), line-heights, letter-spacing optimaux"
```

### 💡 Études de Cas

#### Cas 1 : Refonte Blog Médical
```markdown
Problème : Lisibilité 6/10, rebond élevé
Fonts avant : Arial (système)
Solution :
- Titres : Inter (clarté médicale)
- Corps : Georgia (confort lecture longue)
- Line height : 1.6
- Size : 17px minimum

Résultat : +45% temps passé, -30% rebond
```

#### Cas 2 : App Fintech
```markdown
Challenge : Confiance + Modernité + Chiffres
Fonts :
- Interface : Inter (précision)
- Titres : Poppins (modernité)
- Chiffres : JetBrains Mono (précision)
- Line height : 1.4 (densité info)

Résultat : Score confiance +28%
```

#### Cas 3 : Site E-commerce Mode
```markdown
Objectif : Élégance + Lisibilité
Combo :
- Display : Playfair Display (luxe)
- Interface : Inter (fonctionnel)
- Corps : Crimson Text (confort)
- Contraste : 7:1 minimum

Résultat : Conversion +34%
```

### ⚠️ Erreurs Typographiques Courantes

#### ❌ **Trop de Fonts**
```markdown
❌ 5+ polices différentes = chaos
✅ 2-3 polices maximum, avec variantes
```

#### ❌ **Taille Insuffisante**
```markdown
❌ 12px sur mobile = illisible
✅ 16px minimum, 18px recommandé
```

#### ❌ **Line Height Serré**
```markdown
❌ 1.2 = fatigue oculaire
✅ 1.4-1.6 = confort optimal
```

#### ❌ **Contraste Faible**
```markdown
❌ Gris sur blanc = inaccessible
✅ 4.5:1 minimum vérifié
```

### 🔬 Tests de Typographie

#### 1. **Test de Lisibilité**
```markdown
Méthode : 5 secondes exposition
Questions :
- Message principal compris ?
- Hiérarchie claire ?
- Confort de lecture ?
- Erreurs de lecture ?
```

#### 2. **A/B Testing Typo**
```markdown
Variables :
- Police serif vs sans-serif
- Taille 16px vs 18px
- Line height 1.4 vs 1.6
- Letter spacing -0.02 vs 0
```

#### 3. **Eye-Tracking**
```markdown
Métriques :
- Temps de fixation par ligne
- Pattern de lecture (F, Z, center)
- Saccades et régressions
- Heatmaps typographiques
```

### 📊 Métriques de Performance

#### 1. **Web Vitals Typography**
```markdown
- Largest Contentful Paint (LCP) : < 2.5s
- First Input Delay (FID) : < 100ms
- Cumulative Layout Shift (CLS) : < 0.1
```

#### 2. **Performance Fonts**
```markdown
- Font loading time < 100ms
- FOIT/FOUT impact minimal
- Bundle size fonts < 100KB
- Cache hit rate > 95%
```

### 🎯 Prochaines Étapes

La maîtrise typographique vous ouvre les portes de la composition :

**[📐 2.3 - Grilles et Compositions Modernes](3-grilles-compositions.md)** - Structure et équilibre

---

### 📝 Exercices Pratiques

1. **Audit typographique :** Analysez 3 sites concurrents (fonts, hiérarchie, lisibilité). Notez les patterns qui fonctionnent.

2. **Création de système :** Développez une échelle typographique complète avec tailles, poids, et line-heights optimaux.

3. **Test mobile :** Testez votre typographie actuelle sur mobile. Identifiez les problèmes de lisibilité et proposez des solutions.

*"La typographie est une voix silencieuse qui parle à l'esprit."* - Anonymous
