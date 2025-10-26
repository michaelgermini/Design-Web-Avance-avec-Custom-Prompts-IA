# 💻 4.4 - Génération de Code HTML/CSS/React via Prompts

## Créer des Interfaces Complètes avec l'IA

*"La génération de code IA n'est pas de la magie, c'est de l'ingénierie assistée qui transforme les idées en réalité fonctionnelle."*

La génération de code complète avec l'IA révolutionne la création web. Au lieu de coder chaque ligne manuellement, vous pouvez maintenant décrire votre vision et voir l'IA créer des pages complètes, des applications entières, et des systèmes complexes.

### 🏗️ Architecture de Génération

#### 1. **Niveaux de Génération**
```markdown
📄 Static Pages : HTML/CSS simples
🔄 Interactive Components : React avec state
⚡ Full Applications : Apps complètes avec routing
🗄️ Backend Integration : API et database
```

#### 2. **Stack Technologique**
```markdown
🎨 Frontend : React, Tailwind CSS, TypeScript
⚡ Build : Vite, Webpack, Next.js
📊 State : Redux, Zustand, Context API
🎯 Styling : CSS Grid, Flexbox, Tailwind
```

#### 3. **Workflow de Génération**
```markdown
1️⃣ Specification : Décrire le besoin
2️⃣ Generation : IA crée le code
3️⃣ Refinement : Ajustements manuels
4️⃣ Testing : Validation fonctionnelle
5️⃣ Optimization : Performance et SEO
```

### 📄 Génération HTML/CSS

#### 1. **Landing Page Complète**
```html
<!-- Generated HTML structure -->
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Landing Page</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>
<body class="font-sans bg-gray-50">
    <!-- Navigation -->
    <nav class="bg-white shadow-sm border-b border-gray-200 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex-shrink-0">
                    <h1 class="text-xl font-bold text-gray-900">YourBrand</h1>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-8">
                        <a href="#features" class="text-gray-600 hover:text-gray-900 px-3 py-2 text-sm font-medium transition-colors">Features</a>
                        <a href="#pricing" class="text-gray-600 hover:text-gray-900 px-3 py-2 text-sm font-medium transition-colors">Pricing</a>
                        <a href="#contact" class="text-gray-600 hover:text-gray-900 px-3 py-2 text-sm font-medium transition-colors">Contact</a>
                        <button class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg text-sm font-medium transition-colors">Get Started</button>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="bg-gradient-to-br from-blue-50 to-indigo-100 py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center">
                <h1 class="text-4xl md:text-6xl font-bold text-gray-900 mb-6">
                    Build Amazing
                    <span class="text-blue-500">Products</span>
                </h1>
                <p class="text-xl text-gray-600 mb-8 max-w-3xl mx-auto">
                    Create beautiful, responsive websites and applications with our modern development platform. Start building today.
                </p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center">
                    <button class="bg-blue-500 hover:bg-blue-600 text-white px-8 py-3 rounded-lg text-lg font-medium transition-colors">
                        Start Free Trial
                    </button>
                    <button class="border border-gray-300 hover:border-gray-400 text-gray-700 px-8 py-3 rounded-lg text-lg font-medium transition-colors">
                        View Demo
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">
                    Everything you need to succeed
                </h2>
                <p class="text-xl text-gray-600 max-w-2xl mx-auto">
                    Powerful features designed to help you build faster and scale effortlessly.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="text-center p-6 rounded-lg hover:shadow-lg transition-shadow">
                    <div class="w-16 h-16 bg-blue-100 rounded-lg flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-2">Lightning Fast</h3>
                    <p class="text-gray-600">Optimized performance with industry-leading speed and reliability.</p>
                </div>

                <div class="text-center p-6 rounded-lg hover:shadow-lg transition-shadow">
                    <div class="w-16 h-16 bg-green-100 rounded-lg flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-2">Secure & Reliable</h3>
                    <p class="text-gray-600">Enterprise-grade security with 99.9% uptime guarantee.</p>
                </div>

                <div class="text-center p-6 rounded-lg hover:shadow-lg transition-shadow">
                    <div class="w-16 h-16 bg-purple-100 rounded-lg flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-purple-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-2">Easy Integration</h3>
                    <p class="text-gray-600">Seamlessly integrate with your existing tools and workflows.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="col-span-1 md:col-span-2">
                    <h3 class="text-lg font-semibold mb-4">YourBrand</h3>
                    <p class="text-gray-400 mb-4">Building the future of web development, one component at a time.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white transition-colors">
                            <span class="sr-only">Twitter</span>
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M8.29 20.251c7.547 0 11.675-6.253 11.675-11.675 0-.178 0-.355-.012-.53A8.348 8.348 0 0022 5.92a8.19 8.19 0 01-2.357.646 4.118 4.118 0 001.804-2.27 8.224 8.224 0 01-2.605.996 4.107 4.107 0 00-6.993 3.743 11.65 11.65 0 01-8.457-4.287 4.106 4.106 0 001.27 5.477A4.072 4.072 0 012.8 9.713v.052a4.105 4.105 0 003.292 4.022 4.095 4.095 0 01-1.853.07 4.108 4.108 0 003.834 2.85A8.233 8.233 0 012 18.407a11.616 11.616 0 006.29 1.84"></path>
                            </svg>
                        </a>
                    </div>
                </div>

                <div>
                    <h4 class="text-sm font-semibold uppercase tracking-wider mb-4">Product</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white transition-colors">Features</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition-colors">Pricing</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition-colors">Documentation</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-sm font-semibold uppercase tracking-wider mb-4">Support</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white transition-colors">Help Center</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition-colors">Contact Us</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition-colors">Status</a></li>
                    </ul>
                </div>
            </div>

            <div class="border-t border-gray-800 mt-8 pt-8 text-center">
                <p class="text-gray-400 text-sm">© 2024 YourBrand. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        document.addEventListener('DOMContentLoaded', function() {
            // Add smooth scrolling for anchor links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    document.querySelector(this.getAttribute('href')).scrollIntoView({
                        behavior: 'smooth'
                    });
                });
            });
        });
    </script>
</body>
</html>
```

#### 2. **Responsive CSS Grid Layout**
```css
/* Generated CSS layout system */
.layout-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  padding: 2rem;
}

@media (min-width: 768px) {
  .layout-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 3rem;
  }
}

@media (min-width: 1024px) {
  .layout-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 4rem;
    padding: 4rem;
  }
}

@media (min-width: 1280px) {
  .layout-grid {
    grid-template-columns: repeat(4, 1fr);
    gap: 5rem;
  }
}
```

### ⚛️ Génération React/TypeScript

#### 1. **Component Architecture**
```jsx
// Generated React component structure
import React, { useState, useEffect } from 'react';

interface LandingPageProps {
  title?: string;
  subtitle?: string;
  features?: Feature[];
  testimonials?: Testimonial[];
}

interface Feature {
  id: string;
  title: string;
  description: string;
  icon: string;
}

interface Testimonial {
  id: string;
  name: string;
  role: string;
  content: string;
  avatar: string;
}

const LandingPage: React.FC<LandingPageProps> = ({
  title = "Build Amazing Products",
  subtitle = "Create beautiful, responsive websites and applications with our modern development platform.",
  features = [],
  testimonials = []
}) => {
  const [isMenuOpen, setIsMenuOpen] = useState(false);

  useEffect(() => {
    // Smooth scrolling for anchor links
    const handleAnchorClick = (e: Event) => {
      const target = e.target as HTMLAnchorElement;
      if (target.matches('a[href^="#"]')) {
        e.preventDefault();
        const element = document.querySelector(target.getAttribute('href')!);
        if (element) {
          element.scrollIntoView({ behavior: 'smooth' });
        }
      }
    };

    document.addEventListener('click', handleAnchorClick);
    return () => document.removeEventListener('click', handleAnchorClick);
  }, []);

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Navigation */}
      <nav className="bg-white shadow-sm border-b border-gray-200 sticky top-0 z-50">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between items-center h-16">
            <div className="flex-shrink-0">
              <h1 className="text-xl font-bold text-gray-900">YourBrand</h1>
            </div>

            {/* Desktop navigation */}
            <div className="hidden md:block">
              <div className="ml-10 flex items-baseline space-x-8">
                <a href="#features" className="text-gray-600 hover:text-gray-900 px-3 py-2 text-sm font-medium transition-colors">
                  Features
                </a>
                <a href="#testimonials" className="text-gray-600 hover:text-gray-900 px-3 py-2 text-sm font-medium transition-colors">
                  Testimonials
                </a>
                <a href="#pricing" className="text-gray-600 hover:text-gray-900 px-3 py-2 text-sm font-medium transition-colors">
                  Pricing
                </a>
                <a href="#contact" className="text-gray-600 hover:text-gray-900 px-3 py-2 text-sm font-medium transition-colors">
                  Contact
                </a>
                <button className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg text-sm font-medium transition-colors">
                  Get Started
                </button>
              </div>
            </div>

            {/* Mobile menu button */}
            <div className="md:hidden">
              <button
                onClick={() => setIsMenuOpen(!isMenuOpen)}
                className="inline-flex items-center justify-center p-2 rounded-md text-gray-400 hover:text-gray-500 hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                <span className="sr-only">Open main menu</span>
                {isMenuOpen ? (
                  <svg className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
                  </svg>
                ) : (
                  <svg className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 6h16M4 12h16M4 18h16" />
                  </svg>
                )}
              </button>
            </div>
          </div>
        </div>

        {/* Mobile menu */}
        {isMenuOpen && (
          <div className="md:hidden">
            <div className="px-2 pt-2 pb-3 space-y-1 sm:px-3 bg-white border-t border-gray-200">
              <a href="#features" className="text-gray-600 hover:text-gray-900 block px-3 py-2 text-base font-medium">
                Features
              </a>
              <a href="#testimonials" className="text-gray-600 hover:text-gray-900 block px-3 py-2 text-base font-medium">
                Testimonials
              </a>
              <a href="#pricing" className="text-gray-600 hover:text-gray-900 block px-3 py-2 text-base font-medium">
                Pricing
              </a>
              <a href="#contact" className="text-gray-600 hover:text-gray-900 block px-3 py-2 text-base font-medium">
                Contact
              </a>
              <button className="w-full text-left bg-blue-500 hover:bg-blue-600 text-white px-3 py-2 rounded-lg text-base font-medium">
                Get Started
              </button>
            </div>
          </div>
        )}
      </nav>

      {/* Hero Section */}
      <section className="bg-gradient-to-br from-blue-50 to-indigo-100 py-20">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="text-center">
            <h1 className="text-4xl md:text-6xl font-bold text-gray-900 mb-6">
              {title.split(' ').map((word, index) => (
                <span key={index} className={index === 1 ? 'text-blue-500' : ''}>
                  {word}{' '}
                </span>
              ))}
            </h1>
            <p className="text-xl text-gray-600 mb-8 max-w-3xl mx-auto">
              {subtitle}
            </p>
            <div className="flex flex-col sm:flex-row gap-4 justify-center">
              <button className="bg-blue-500 hover:bg-blue-600 text-white px-8 py-3 rounded-lg text-lg font-medium transition-colors">
                Start Free Trial
              </button>
              <button className="border border-gray-300 hover:border-gray-400 text-gray-700 px-8 py-3 rounded-lg text-lg font-medium transition-colors">
                View Demo
              </button>
            </div>
          </div>
        </div>
      </section>

      {/* Features Section */}
      <section id="features" className="py-20 bg-white">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="text-center mb-16">
            <h2 className="text-3xl md:text-4xl font-bold text-gray-900 mb-4">
              Everything you need to succeed
            </h2>
            <p className="text-xl text-gray-600 max-w-2xl mx-auto">
              Powerful features designed to help you build faster and scale effortlessly.
            </p>
          </div>

          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            {features.map(feature => (
              <div key={feature.id} className="text-center p-6 rounded-lg hover:shadow-lg transition-shadow">
                <div className="w-16 h-16 bg-blue-100 rounded-lg flex items-center justify-center mx-auto mb-4">
                  <span className="text-2xl">{feature.icon}</span>
                </div>
                <h3 className="text-xl font-semibold text-gray-900 mb-2">{feature.title}</h3>
                <p className="text-gray-600">{feature.description}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Testimonials Section */}
      <section id="testimonials" className="py-20 bg-gray-50">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="text-center mb-16">
            <h2 className="text-3xl md:text-4xl font-bold text-gray-900 mb-4">
              Loved by developers worldwide
            </h2>
          </div>

          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            {testimonials.map(testimonial => (
              <div key={testimonial.id} className="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                <div className="flex items-center mb-4">
                  <img src={testimonial.avatar} alt={testimonial.name} className="w-12 h-12 rounded-full mr-4" />
                  <div>
                    <h4 className="font-semibold text-gray-900">{testimonial.name}</h4>
                    <p className="text-gray-600 text-sm">{testimonial.role}</p>
                  </div>
                </div>
                <p className="text-gray-600 italic">"{testimonial.content}"</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-gray-900 text-white py-12">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="grid grid-cols-1 md:grid-cols-4 gap-8">
            <div className="col-span-1 md:col-span-2">
              <h3 className="text-lg font-semibold mb-4">YourBrand</h3>
              <p className="text-gray-400 mb-4">Building the future of web development, one component at a time.</p>
            </div>

            <div>
              <h4 className="text-sm font-semibold uppercase tracking-wider mb-4">Product</h4>
              <ul className="space-y-2">
                <li><a href="#" className="text-gray-400 hover:text-white transition-colors">Features</a></li>
                <li><a href="#" className="text-gray-400 hover:text-white transition-colors">Pricing</a></li>
                <li><a href="#" className="text-gray-400 hover:text-white transition-colors">Documentation</a></li>
              </ul>
            </div>

            <div>
              <h4 className="text-sm font-semibold uppercase tracking-wider mb-4">Support</h4>
              <ul className="space-y-2">
                <li><a href="#" className="text-gray-400 hover:text-white transition-colors">Help Center</a></li>
                <li><a href="#" className="text-gray-400 hover:text-white transition-colors">Contact Us</a></li>
                <li><a href="#" className="text-gray-400 hover:text-white transition-colors">Status</a></li>
              </ul>
            </div>
          </div>

          <div className="border-t border-gray-800 mt-8 pt-8 text-center">
            <p className="text-gray-400 text-sm">© 2024 YourBrand. All rights reserved.</p>
          </div>
        </div>
      </footer>
    </div>
  );
};

export default LandingPage;
```

#### 2. **State Management et API**
```jsx
// Generated React with API integration
import React, { useState, useEffect } from 'react';

interface Product {
  id: number;
  name: string;
  price: number;
  image: string;
  category: string;
  rating: number;
  reviews: number;
}

interface ProductGridProps {
  category?: string;
  searchTerm?: string;
  sortBy?: 'name' | 'price' | 'rating';
}

const ProductGrid: React.FC<ProductGridProps> = ({
  category,
  searchTerm,
  sortBy = 'name'
}) => {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [filters, setFilters] = useState({
    category: category || 'all',
    priceRange: [0, 1000],
    rating: 0
  });

  useEffect(() => {
    fetchProducts();
  }, [category, searchTerm, sortBy]);

  const fetchProducts = async () => {
    setLoading(true);
    setError(null);

    try {
      let url = '/api/products';
      const params = new URLSearchParams();

      if (category && category !== 'all') {
        params.append('category', category);
      }
      if (searchTerm) {
        params.append('search', searchTerm);
      }
      if (sortBy) {
        params.append('sort', sortBy);
      }

      if (params.toString()) {
        url += `?${params.toString()}`;
      }

      const response = await fetch(url);
      if (!response.ok) {
        throw new Error('Failed to fetch products');
      }

      const data = await response.json();
      setProducts(data);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'An error occurred');
    } finally {
      setLoading(false);
    }
  };

  const filteredProducts = products.filter(product => {
    const matchesCategory = filters.category === 'all' || product.category === filters.category;
    const matchesPrice = product.price >= filters.priceRange[0] && product.price <= filters.priceRange[1];
    const matchesRating = product.rating >= filters.rating;

    return matchesCategory && matchesPrice && matchesRating;
  });

  if (loading) {
    return (
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        {Array.from({ length: 8 }).map((_, index) => (
          <div key={index} className="bg-white rounded-lg shadow-sm border border-gray-200 p-6 animate-pulse">
            <div className="w-full h-48 bg-gray-200 rounded-md mb-4"></div>
            <div className="h-4 bg-gray-200 rounded mb-2"></div>
            <div className="h-4 bg-gray-200 rounded w-3/4"></div>
          </div>
        ))}
      </div>
    );
  }

  if (error) {
    return (
      <div className="text-center py-12">
        <div className="text-red-500 mb-4">
          <svg className="w-16 h-16 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.732-.833-2.464 0L3.34 16.5c-.77.833.192 2.5 1.732 2.5z" />
          </svg>
        </div>
        <h3 className="text-lg font-semibold text-gray-900 mb-2">Error loading products</h3>
        <p className="text-gray-600 mb-4">{error}</p>
        <button
          onClick={fetchProducts}
          className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition-colors"
        >
          Try Again
        </button>
      </div>
    );
  }

  if (filteredProducts.length === 0) {
    return (
      <div className="text-center py-12">
        <div className="text-gray-400 mb-4">
          <svg className="w-16 h-16 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0h-2.586a1 1 0 00-.707.293l-2.414 2.414a1 1 0 01-.707.293h-3.172a1 1 0 01-.707-.293l-2.414-2.414A1 1 0 006.586 13H4" />
          </svg>
        </div>
        <h3 className="text-lg font-semibold text-gray-900 mb-2">No products found</h3>
        <p className="text-gray-600">Try adjusting your filters or search terms.</p>
      </div>
    );
  }

  return (
    <div className="space-y-6">
      {/* Filters */}
      <div className="flex flex-wrap gap-4 p-4 bg-white rounded-lg border border-gray-200">
        <select
          value={filters.category}
          onChange={(e) => setFilters(prev => ({ ...prev, category: e.target.value }))}
          className="border border-gray-300 rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          <option value="all">All Categories</option>
          <option value="electronics">Electronics</option>
          <option value="clothing">Clothing</option>
          <option value="books">Books</option>
        </select>

        <select
          value={sortBy}
          onChange={(e) => setFilters(prev => ({ ...prev, sortBy: e.target.value as any }))}
          className="border border-gray-300 rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          <option value="name">Name</option>
          <option value="price">Price</option>
          <option value="rating">Rating</option>
        </select>
      </div>

      {/* Product grid */}
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        {filteredProducts.map(product => (
          <div key={product.id} className="bg-white rounded-lg shadow-sm border border-gray-200 overflow-hidden hover:shadow-md transition-shadow">
            <img
              src={product.image}
              alt={product.name}
              className="w-full h-48 object-cover"
              loading="lazy"
            />
            <div className="p-4">
              <h3 className="font-medium text-gray-900 mb-1">{product.name}</h3>
              <p className="text-gray-600 text-sm mb-2">${product.price}</p>
              <div className="flex items-center mb-3">
                <div className="flex items-center">
                  {Array.from({ length: 5 }).map((_, index) => (
                    <svg
                      key={index}
                      className={`w-4 h-4 ${index < product.rating ? 'text-yellow-400' : 'text-gray-300'}`}
                      fill="currentColor"
                      viewBox="0 0 20 20"
                    >
                      <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
                    </svg>
                  ))}
                </div>
                <span className="text-sm text-gray-600 ml-2">({product.reviews})</span>
              </div>
              <button className="w-full bg-blue-500 hover:bg-blue-600 text-white py-2 px-4 rounded-md text-sm font-medium transition-colors">
                Add to Cart
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default ProductGrid;
```

### 🎯 Prompts IA pour Génération de Code

#### 1. **Landing Page Complete**
```markdown
"Create a complete responsive landing page for [PRODUCT/SERVICE] with:

SECTIONS REQUIRED:
1. Navigation header (logo, menu, CTA button)
2. Hero section (compelling headline, subtitle, two CTA buttons)
3. Features section (3-4 feature cards with icons)
4. Testimonials section (3 customer testimonials with photos)
5. Pricing section (3 pricing tiers)
6. Footer (links, social media, legal)

DESIGN REQUIREMENTS:
- Modern, professional aesthetic
- [COLOR SCHEME] color palette
- Mobile-first responsive design
- Smooth animations and transitions
- Accessibility compliant (WCAG AA)
- Performance optimized

TECHNICAL SPECIFICATIONS:
- HTML5 semantic structure
- Tailwind CSS utility classes
- Vanilla JavaScript for interactions
- Mobile menu functionality
- Smooth scrolling navigation
- Form validation (if applicable)

RESPONSIVE BREAKPOINTS:
- Mobile: 320px - 768px (single column)
- Tablet: 768px - 1024px (two columns)
- Desktop: 1024px+ (multi-column layout)

Provide: Complete HTML file, responsive CSS, JavaScript functionality, accessibility features."
```

#### 2. **React Application Complexe**
```markdown
"Build a complete React application for [APPLICATION TYPE] with:

CORE FUNCTIONALITY:
- User authentication (login/register)
- Dashboard with data visualization
- CRUD operations for [DATA TYPE]
- Search and filtering capabilities
- Responsive navigation system

TECHNICAL STACK:
- React 18 with TypeScript
- Tailwind CSS for styling
- React Router for navigation
- Context API for state management
- Custom hooks for API calls
- Form handling with validation

COMPONENTS TO INCLUDE:
1. Layout components (Header, Sidebar, Footer)
2. Authentication components (Login, Register, Protected Route)
3. Dashboard components (Charts, Cards, Tables)
4. Form components (Create, Edit, Delete)
5. Navigation components (Menu, Breadcrumbs)
6. Loading and error states

RESPONSIVE DESIGN:
- Mobile-first approach
- Touch-friendly interactions
- Collapsible navigation
- Adaptive layouts
- Performance optimization

Include: Complete application code, TypeScript interfaces, custom hooks, responsive design, error handling, loading states."
```

#### 3. **API Integration et State Management**
```markdown
"Create a React application with complete API integration for [DATA TYPE] management:

API REQUIREMENTS:
- RESTful API endpoints (GET, POST, PUT, DELETE)
- Error handling and loading states
- Pagination and filtering
- Real-time data updates
- Authentication and authorization

STATE MANAGEMENT:
- Context API for global state
- Custom hooks for API calls
- Optimistic updates
- Error state management
- Loading state coordination

COMPONENTS:
- Data list with search and filters
- Data creation/editing forms
- Data detail views
- Dashboard with metrics
- Navigation and breadcrumbs

RESPONSIVE FEATURES:
- Mobile-optimized data tables
- Touch-friendly form controls
- Adaptive chart displays
- Progressive disclosure
- Offline capability considerations

Include: API service layer, state management setup, component architecture, responsive design, error handling, performance optimization."
```

### 💡 Études de Cas

#### Cas 1 : Marketplace E-commerce (Génération en 3h)
```markdown
Challenge : Plateforme complexe, délai serré
Génération IA :
1. Landing page responsive (30 min)
2. Product catalog avec recherche (45 min)
3. User authentication system (45 min)
4. Shopping cart et checkout (1h)
5. Admin dashboard (45 min)

Technologies :
- Next.js + TypeScript
- Tailwind CSS
- Prisma ORM
- Stripe integration
- Vercel deployment

Résultat : Application complète, 95% code généré par IA, performance 98+ Lighthouse
```

#### Cas 2 : Dashboard Analytics
```markdown
Challenge : Visualisations complexes, données temps réel
Solution IA :
- Chart components generation
- Real-time data integration
- Responsive dashboard layouts
- Filter and export functionality
- Performance optimization

Architecture :
- React + Chart.js
- WebSocket integration
- CSS Grid responsive
- Component lazy loading
- Bundle optimization

Performance :
- Initial load : < 1.5s
- Chart rendering : 60fps
- Memory usage : Optimized
- Bundle size : 40% reduction
```

#### Cas 3 : Application Mobile PWA
```markdown
Challenge : App mobile performante, offline-first
Génération :
1. PWA manifest et service worker
2. Offline data synchronization
3. Push notification system
4. Camera and location integration
5. Performance optimization

Features :
- Service Worker caching
- Background sync
- IndexedDB storage
- Responsive design
- Touch interactions

Performance :
- Offline functionality : 100%
- Load time : < 2s
- Battery impact : Minimal
- Network efficiency : 90%+
```

### ⚠️ Erreurs de Génération à Éviter

#### ❌ **Code Non Testé**
```markdown
❌ Déployer code IA sans validation
✅ Tester chaque fonctionnalité critique

❌ Ignorer edge cases
✅ Couvrir tous les scenarios
```

#### ❌ **Performance Ignorée**
```markdown
❌ Code non optimisé
✅ Performance-first generation

❌ Bundle size non contrôlé
✅ Optimisation dès la création
```

#### ❌ **Accessibilité Oubliée**
```markdown
❌ Code non accessible
✅ WCAG compliance intégré

❌ Tests d'accessibilité manuels
✅ Tests automatisés
```

### 🔬 Tests et Validation

#### 1. **Automated Testing**
```bash
# Unit tests
npm run test:unit

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# Performance tests
npm run test:performance
```

#### 2. **Code Quality**
```bash
# Linting
npm run lint

# Type checking
npm run type-check

# Bundle analysis
npm run analyze

# Accessibility testing
npm run test:a11y
```

#### 3. **Visual Testing**
```bash
# Visual regression
npm run test:visual

# Responsive testing
npm run test:responsive

# Cross-browser testing
npm run test:browser
```

### 📊 Métriques de Succès

#### 1. **Development Velocity**
```markdown
⏱️ Code generation : 90% faster
📦 Application creation : 5x acceleration
🔄 Feature implementation : 80% reduction
👥 Team productivity : 70% improvement
```

#### 2. **Quality Metrics**
```markdown
🎯 Performance : 95+ Lighthouse
♿ Accessibility : 100% WCAG AA
🔧 Code quality : 90%+ score
📱 Responsive : 100% coverage
```

#### 3. **Business Impact**
```markdown
💰 Development cost : 60% reduction
🚀 Time to market : 70% faster
🔄 Bug reduction : 50% decrease
😊 User satisfaction : 40% increase
```

### 🎯 Prochaines Étapes

La maîtrise de la génération de code vous ouvre les portes des nouvelles frontières :

**[🚀 4.5 - Design-to-Code : Nouvelles Frontières](5-design-to-code.md)** - IA avancée

---

### 📝 Exercices Pratiques

1. **Code generation challenge :** Générez une application complète avec l'IA (landing page + dashboard + API).

2. **Performance optimization :** Créez une application complexe et optimisez-la pour 95+ Lighthouse score.

3. **Responsive mastery :** Développez une interface complexe responsive avec CSS Grid et testez sur 10 devices.

*"La génération de code IA n'est pas une fin en soi, c'est le début d'une nouvelle ère de développement créatif."*