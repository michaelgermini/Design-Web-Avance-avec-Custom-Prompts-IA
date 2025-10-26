# 🧩 Custom Prompts - ChatGPT & Cursor

## Prompts Spécialisés pour l'Intégration et l'Automatisation

Cette section contient des prompts avancés pour ChatGPT et Cursor, conçus pour accélérer l'intégration design-code, optimiser les performances, et automatiser les workflows de développement modernes.

### 💬 Convertir un Composant Figma en Code React/Tailwind

#### Prompt 1 : Composant Simple avec Variants
```
Convert this Figma component to a React component with TypeScript:

FIGMA COMPONENT SPECIFICATIONS:
- Component name: Button
- Frame: 120px x 40px
- Background: Primary blue (#3B82F6)
- Text: "Click me" (white, 14px, medium weight)
- Border radius: 8px
- Padding: 12px horizontal, 8px vertical
- Hover state: Darker blue (#2563EB), scale 1.02
- Disabled state: Gray background (#9CA3AF), 50% opacity

REQUIREMENTS:
- React functional component with TypeScript
- Tailwind CSS utility classes
- Props for variants (primary, secondary, ghost)
- Props for sizes (sm, md, lg)
- Props for states (default, hover, active, disabled)
- Accessibility attributes (ARIA, keyboard navigation)
- Performance optimization (memo, callback)

RESPONSIVE DESIGN:
- Mobile: Touch-friendly 44px minimum height
- Tablet: Standard sizing
- Desktop: Hover effects and transitions

ANIMATIONS:
- Smooth hover transitions (200ms)
- Scale effect on click (150ms)
- Focus ring for accessibility
- Reduced motion support

Include: TypeScript interfaces, usage examples, accessibility notes, responsive behavior documentation.
```

#### Prompt 2 : Composant Complexe avec Auto-layout
```
Convert this Figma card component to React with advanced features:

FIGMA COMPONENT DETAILS:
- Card dimensions: 320px x 400px
- Auto-layout: Vertical stacking
- Background: White with subtle shadow
- Border radius: 12px
- Image section: 200px height, aspect ratio 16:9
- Content padding: 24px all sides
- Typography: Title (20px bold), description (14px regular)
- Badge: Top-right corner, blue background
- Actions: Two buttons at bottom, spaced 12px

INTERACTIVE FEATURES:
- Hover: Shadow elevation, slight scale up
- Click: Ripple effect, state change
- Loading state: Skeleton animation
- Error state: Red border, error message
- Empty state: Placeholder content

RESPONSIVE VARIANTS:
- Mobile: Single column, full-width
- Tablet: Two-column grid
- Desktop: Three-column grid, enhanced spacing
- Large screens: Four-column, maximum content

ADVANCED FUNCTIONALITY:
- Image lazy loading
- Progressive enhancement
- Error boundary integration
- Performance monitoring
- Accessibility compliance

Style: Production-ready, performant, accessible React component with comprehensive features.
```

#### Prompt 3 : Navigation Responsive Complexe
```
Create a responsive navigation component from this Figma design:

FIGMA NAVIGATION SPEC:
- Desktop: Horizontal bar with logo, 5 menu items, user actions
- Mobile: Hamburger menu that slides in from left
- Logo: 40px height, left-aligned
- Menu items: Home, Products, Services, About, Contact
- User actions: Search, Cart (with badge), Profile
- Colors: Primary #2563EB, Text #1F2937, Background #FFFFFF

RESPONSIVE BREAKPOINTS:
- Mobile (320px-768px): Hamburger menu, stacked layout
- Tablet (768px-1024px): Condensed horizontal menu
- Desktop (1024px+): Full horizontal menu with all items
- Large (1440px+): Extended menu with additional features

INTERACTION DETAILS:
- Smooth slide animations (300ms)
- Backdrop blur on mobile menu
- Active state indicators
- Keyboard navigation support
- Focus management for accessibility
- Touch gesture support (swipe to close)

ADVANCED FEATURES:
- Search functionality with autocomplete
- Cart counter with animation
- User profile dropdown
- Breadcrumb integration
- Mobile-first responsive design

Include: Complete React component, mobile menu logic, accessibility features, responsive CSS, animation system.
```

### ⚙️ Analyser et Optimiser le Code d'un Design

#### Prompt 1 : Performance Audit et Optimisation
```
Analyze this React component for performance issues and provide optimizations:

COMPONENT CODE:
[PASTE COMPONENT CODE]

PERFORMANCE ANALYSIS:
1. Bundle size impact assessment
2. Render performance optimization
3. Memory leak detection
4. Re-render prevention strategies
5. Loading performance improvement
6. Network request optimization
7. Image and asset optimization

OPTIMIZATION STRATEGIES:
- Code splitting implementation
- Lazy loading setup
- Memoization techniques
- Virtualization for large lists
- Caching strategies
- Bundle analysis and reduction

RESPONSIVE OPTIMIZATION:
- Mobile performance considerations
- Touch interaction optimization
- Battery consumption impact
- Network efficiency analysis
- Progressive enhancement

Include: Performance metrics, optimization code, bundle size improvements, loading speed enhancements, responsive optimizations.
```

#### Prompt 2 : Code Review et Qualité
```
Conduct a comprehensive code review of this React component:

CODE TO REVIEW:
[PASTE COMPONENT CODE]

REVIEW CRITERIA:
1. Code structure and organization
2. TypeScript usage and type safety
3. React best practices compliance
4. Performance optimization opportunities
5. Accessibility implementation
6. Security vulnerability assessment
7. Maintainability and readability
8. Test coverage analysis

IMPROVEMENT RECOMMENDATIONS:
- Refactoring suggestions
- Best practice implementations
- Error handling improvements
- Documentation additions
- Testing strategy
- Performance optimizations

Style: Professional code review with specific recommendations, implementation examples, and improvement metrics.
```

#### Prompt 3 : Architecture et Patterns
```
Analyze this component architecture and suggest improvements:

COMPONENT ARCHITECTURE:
[DESCRIBE COMPONENT STRUCTURE]

ARCHITECTURAL ANALYSIS:
1. Component composition patterns
2. State management strategy
3. Data flow optimization
4. Reusability assessment
5. Scalability considerations
6. Integration patterns
7. Error handling architecture

IMPROVEMENT SUGGESTIONS:
- Design pattern implementation
- State management optimization
- Component decomposition
- API integration improvements
- Testing architecture
- Documentation structure

Provide: Architectural improvements, pattern implementations, state management optimization, integration enhancements.
```

### 🧩 Créer un Système de Thème Automatique (Light/Dark)

#### Prompt 1 : Système de Thème Complet
```
Create a comprehensive theme system with light/dark mode for this React application:

THEME REQUIREMENTS:
- CSS custom properties for colors
- JavaScript theme object for runtime
- TypeScript types for type safety
- React context for state management
- Tailwind CSS integration
- System preference detection
- Manual toggle functionality

COLOR PALETTES:
Light mode:
- Background: #FFFFFF
- Surface: #F9FAFB
- Text primary: #1F2937
- Text secondary: #6B7280
- Primary: #3B82F6
- Border: #E5E7EB

Dark mode:
- Background: #111827
- Surface: #1F2937
- Text primary: #F9FAFB
- Text secondary: #D1D5DB
- Primary: #60A5FA
- Border: #374151

THEME FEATURES:
- Smooth transitions between modes
- Component-level theme adaptation
- Local storage persistence
- System preference detection
- Manual override capability
- Performance optimization

Include: Theme context, custom hooks, CSS variables, Tailwind integration, component examples, transition animations.
```

#### Prompt 2 : Composants à Thème Adaptatif
```
Create theme-aware components that automatically adapt to light/dark mode:

COMPONENT TYPES:
1. Card components with theme variants
2. Form elements with theme styling
3. Navigation with theme transitions
4. Data visualization with theme colors
5. Modal and overlay components

THEME INTEGRATION:
- CSS custom properties usage
- React context integration
- Tailwind CSS theme classes
- Smooth transition animations
- Performance optimization
- Accessibility compliance

RESPONSIVE THEMES:
- Mobile theme considerations
- High contrast mode support
- Reduced motion preferences
- Color blindness adaptation
- System preference detection

Include: Theme-aware component library, responsive variants, accessibility features, performance optimizations, usage examples.
```

#### Prompt 3 : Thème Dynamique avec Personnalisation
```
Build an advanced theme system with user customization capabilities:

THEME CUSTOMIZATION:
- Color palette editor
- Typography scale adjustment
- Spacing system customization
- Component styling overrides
- Preset theme collections
- Real-time preview

ADVANCED FEATURES:
- Theme inheritance system
- Component-level theming
- CSS-in-JS integration
- Runtime theme switching
- Performance monitoring
- Accessibility validation

USER INTERFACE:
- Theme customization panel
- Color picker integration
- Typography controls
- Preview system
- Export/import functionality
- Sharing capabilities

Style: Advanced, customizable theme system with user-friendly interface and comprehensive functionality.
```

### 🪄 Générer une Landing Page Complète depuis un Concept

#### Prompt 1 : Landing Page E-commerce
```
Create a complete responsive landing page for an e-commerce platform:

PAGE SECTIONS:
1. Hero section (compelling headline, CTA, background image)
2. Product categories (grid layout with images)
3. Featured products (carousel with pricing)
4. Customer testimonials (social proof)
5. Newsletter signup (lead generation)
6. Footer (links, social media, contact)

DESIGN REQUIREMENTS:
- Modern, conversion-optimized design
- Color scheme: [SPECIFY COLORS]
- Typography: Clean, readable hierarchy
- Mobile-first responsive design
- Performance optimized
- Accessibility compliant

INTERACTIVE FEATURES:
- Smooth scrolling navigation
- Product hover effects
- Testimonial carousel
- Form validation
- Loading states
- Error handling

TECHNICAL SPECIFICATIONS:
- React + TypeScript
- Tailwind CSS styling
- Responsive breakpoints
- SEO optimization
- Performance monitoring

Include: Complete application code, responsive design, interactive features, SEO optimization, performance considerations.
```

#### Prompt 2 : SaaS Landing Page
```
Build a comprehensive SaaS landing page with advanced features:

HERO SECTION:
- Compelling value proposition
- Feature highlights
- Primary CTA (free trial)
- Secondary CTA (demo)
- Trust indicators

FEATURES SECTION:
- Three-column feature grid
- Icons and descriptions
- Interactive hover effects
- Benefit-focused copy

PRICING SECTION:
- Three pricing tiers
- Feature comparison table
- Money-back guarantee
- FAQ integration

SOCIAL PROOF:
- Customer testimonials
- Logo carousel
- Case studies
- Trust badges

TECHNICAL FEATURES:
- A/B testing ready
- Conversion tracking
- Lead capture forms
- Performance optimization
- Mobile responsive

Style: Conversion-optimized, professional SaaS landing page with comprehensive functionality.
```

#### Prompt 3 : Portfolio/CV Landing Page
```
Create a modern portfolio landing page for a creative professional:

PORTFOLIO SECTIONS:
1. Hero with name, title, and tagline
2. About section with skills and experience
3. Portfolio showcase (filterable grid)
4. Services offered with pricing
5. Client testimonials and reviews
6. Contact form and information

DESIGN AESTHETIC:
- Clean, modern design
- Creative industry appropriate
- Personal branding integration
- Visual hierarchy optimization
- Mobile-first responsive

INTERACTIVE ELEMENTS:
- Smooth scroll navigation
- Project filtering system
- Contact form with validation
- Social media integration
- Loading animations
- Responsive image galleries

SEO OPTIMIZATION:
- Semantic HTML structure
- Meta tags and descriptions
- Open Graph integration
- Schema markup
- Performance optimization

Include: Complete portfolio site, responsive design, SEO optimization, contact functionality, project showcase.
```

### 🎯 Prompts Spécialisés par Stack Technique

#### React + Next.js 14
```
Create a Next.js 14 application with App Router for [APPLICATION TYPE]:

PROJECT STRUCTURE:
- App Router architecture (/app directory)
- Server and client components
- Layout and page organization
- API routes integration
- Database integration (if needed)

MODERN FEATURES:
- Server components for performance
- Client components for interactivity
- Streaming and suspense
- Edge runtime optimization
- Image optimization
- SEO enhancement

ADVANCED FUNCTIONALITY:
- User authentication system
- Database operations (CRUD)
- Real-time features
- File upload handling
- Performance monitoring
- Accessibility compliance

Style: Modern Next.js 14 application with latest features, performance optimization, and comprehensive functionality.
```

#### React + TypeScript + Tailwind
```
Build a React application with TypeScript and Tailwind CSS:

TYPE SAFETY:
- Comprehensive TypeScript interfaces
- Generic component types
- API response typing
- Event handler typing
- State management typing

COMPONENT ARCHITECTURE:
- Reusable component library
- Props interface documentation
- Component composition patterns
- Performance optimization
- Accessibility integration

STYLING SYSTEM:
- Tailwind CSS utility classes
- Custom design tokens
- Responsive design system
- Theme switching capability
- Animation system

Include: TypeScript configuration, component types, responsive styling, accessibility features, performance optimizations.
```

#### Performance Optimization
```
Optimize this React application for maximum performance:

PERFORMANCE GOALS:
- Lighthouse score 95+
- Core Web Vitals optimization
- Bundle size reduction
- Loading speed improvement
- Runtime performance enhancement

OPTIMIZATION TECHNIQUES:
1. Code splitting and lazy loading
2. Image optimization (WebP, responsive)
3. CSS and JavaScript minification
4. Critical CSS inlining
5. Font loading optimization
6. Bundle analysis and tree shaking
7. Caching strategies
8. CDN integration

MOBILE OPTIMIZATION:
- Touch interaction performance
- Battery consumption reduction
- Network efficiency
- Offline capability
- Progressive enhancement

Include: Performance audit, optimization implementation, monitoring setup, mobile enhancements, success metrics.
```

### 🔧 Prompts pour Outils Spécifiques

#### Cursor-Specific Features
```
Leverage Cursor's AI capabilities to enhance this React component:

CURSOR FEATURES TO USE:
1. Auto-completion and suggestions
2. Code refactoring assistance
3. Test generation
4. Documentation creation
5. Performance optimization
6. Accessibility improvements

COMPONENT ENHANCEMENT:
- Add comprehensive TypeScript types
- Implement error boundaries
- Add performance monitoring
- Generate unit tests
- Create usage documentation
- Optimize for accessibility

AI ASSISTANCE:
- Explain complex code sections
- Suggest improvements
- Generate related components
- Create testing scenarios
- Optimize performance
- Ensure best practices

Style: Cursor-optimized component with AI assistance, comprehensive features, and production-ready quality.
```

#### ChatGPT Code Generation
```
Generate production-ready React code using ChatGPT's capabilities:

CODE GENERATION REQUIREMENTS:
1. Modern React patterns (hooks, context)
2. TypeScript for type safety
3. Tailwind CSS for styling
4. Responsive design principles
5. Accessibility compliance
6. Performance optimization
7. Error handling
8. Loading states

ADVANCED FEATURES:
- State management optimization
- API integration patterns
- Component composition
- Performance monitoring
- Testing preparation
- Documentation generation

PRODUCTION READINESS:
- Error boundaries
- Loading skeletons
- Accessibility features
- Performance optimization
- SEO considerations
- Deployment preparation

Style: Production-ready, optimized, accessible React code with comprehensive features.
```

### 🚀 Workflows Complets avec Prompts

#### Workflow 1 : Application Complète en 1h
```markdown
1. "Landing page responsive" (15 min)
2. "Dashboard avec data visualization" (20 min)
3. "Authentication system" (15 min)
4. "API integration" (10 min)
5. "Performance optimization" (5 min)

Total: 1h15 pour application fonctionnelle
```

#### Workflow 2 : Design System Implementation
```markdown
1. "Design token extraction" (10 min)
2. "Component library generation" (20 min)
3. "Responsive variants creation" (15 min)
4. "Documentation automation" (10 min)
5. "Testing implementation" (5 min)

Total: 1h pour design system complet
```

#### Workflow 3 : Performance Optimization
```markdown
1. "Performance audit" (5 min)
2. "Bundle optimization" (10 min)
3. "Loading optimization" (10 min)
4. "Responsive optimization" (10 min)
5. "Monitoring setup" (5 min)

Total: 40 min pour optimisation complète
```

### 📊 Mesure de Succès des Prompts

#### Métriques Quantitatives
```markdown
⏱️ Development time : 85% reduction
🎯 Code quality : 95%+ score
🔄 Feature implementation : 90% faster
📱 Responsive coverage : 100%
♿ Accessibility : 100% compliant
```

#### Métriques Qualitatives
```markdown
✨ Code maintainability : 90% improvement
🔧 Developer experience : 85% satisfaction
🚀 Performance impact : 50% improvement
📚 Documentation quality : 95% coverage
```

*"Les bons prompts transforment l'IA d'un outil en un partenaire de développement extraordinaire."*