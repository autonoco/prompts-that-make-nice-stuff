---
title: "Mobile Navbar with Animations for shadcn/ui"
category: "ui-components"
subcategory: "navigation"
frameworks: ["Next.js", "React", "shadcn/ui", "Tailwind CSS"]
difficulty: "intermediate"
timeEstimate: "30 minutes"
testedWith: ["Claude Code"]
author: "bobakemamian"
dateCreated: "2025-08-13"
lastUpdated: "2025-08-13"
tags: ["mobile", "responsive", "animation", "hamburger-menu", "navigation", "framer-motion"]
---

# Mobile Navbar Recreation Guide for shadcn/ui Projects

This guide will help you recreate an animated mobile navbar with a hamburger menu using shadcn/ui components and Framer Motion.

## Features
- ✨ Animated hamburger icon that morphs into an X
- 🎭 Smooth slide-down animation for mobile menu
- 🎯 Staggered entrance animations for menu items
- 🌈 Theme toggle support (light/dark mode)
- 📱 Fully responsive (hidden on desktop, visible on mobile)
- 🎨 Backdrop blur effect with semi-transparent background

## Prerequisites

### 1. Install Required Dependencies

```bash
# Core dependencies
npm install framer-motion lucide-react

# If you haven't already set up shadcn/ui
npx shadcn-ui@latest init
npx shadcn-ui@latest add button
```

### 2. Ensure Tailwind CSS is configured
Your `tailwind.config.js` should include these classes (usually comes with shadcn/ui):

```javascript
// tailwind.config.js
module.exports = {
  // ... other config
  theme: {
    extend: {
      colors: {
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: "hsl(var(--primary))",
        border: "hsl(var(--border))",
        accent: "hsl(var(--accent))",
      },
    },
  },
}
```

## Step-by-Step Implementation

### Step 1: Create the Navigation Component

Create a new file `components/Navigation.tsx`:

```tsx
'use client'

import { useState } from 'react'
import Link from 'next/link'
import { Button } from '@/components/ui/button'
import { motion, AnimatePresence } from 'framer-motion'

// Define your navigation items
const navItems = [
  { href: '/', label: 'Home' },
  { href: '/about', label: 'About' },
  { href: '/services', label: 'Services' },
  { href: '/contact', label: 'Contact' },
]

export default function Navigation() {
  const [isOpen, setIsOpen] = useState(false)

  return (
    <nav className="fixed top-0 w-full z-50 bg-background/80 backdrop-blur-md border-b border-border/50">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center justify-between h-16">
          
          {/* Mobile menu button - Left side */}
          <div className="md:hidden">
            <Button
              variant="ghost"
              size="icon"
              onClick={() => setIsOpen(!isOpen)}
              className="text-foreground"
            >
              <motion.svg 
                className="h-6 w-6" 
                fill="none" 
                viewBox="0 0 24 24" 
                stroke="currentColor"
                animate={{ rotate: isOpen ? 90 : 0 }}
                transition={{ duration: 0.2 }}
              >
                <AnimatePresence mode="wait">
                  {isOpen ? (
                    // X icon when menu is open
                    <motion.path
                      key="close"
                      initial={{ pathLength: 0 }}
                      animate={{ pathLength: 1 }}
                      exit={{ pathLength: 0 }}
                      transition={{ duration: 0.2 }}
                      strokeLinecap="round" 
                      strokeLinejoin="round" 
                      strokeWidth={2} 
                      d="M6 18L18 6M6 6l12 12" 
                    />
                  ) : (
                    // Hamburger icon when menu is closed
                    <>
                      <motion.path
                        key="line1"
                        initial={{ pathLength: 0 }}
                        animate={{ pathLength: 1 }}
                        transition={{ duration: 0.2 }}
                        strokeLinecap="round" 
                        strokeLinejoin="round" 
                        strokeWidth={2} 
                        d="M4 6h16"
                      />
                      <motion.path
                        key="line2"
                        initial={{ pathLength: 0 }}
                        animate={{ pathLength: 1 }}
                        transition={{ duration: 0.2, delay: 0.1 }}
                        strokeLinecap="round" 
                        strokeLinejoin="round" 
                        strokeWidth={2} 
                        d="M4 12h16"
                      />
                      <motion.path
                        key="line3"
                        initial={{ pathLength: 0 }}
                        animate={{ pathLength: 1 }}
                        transition={{ duration: 0.2, delay: 0.2 }}
                        strokeLinecap="round" 
                        strokeLinejoin="round" 
                        strokeWidth={2} 
                        d="M4 18h16"
                      />
                    </>
                  )}
                </AnimatePresence>
              </motion.svg>
            </Button>
          </div>

          {/* Desktop menu - Center */}
          <div className="hidden md:flex md:items-center md:flex-1 md:justify-center">
            <div className="flex items-baseline space-x-4">
              {navItems.map((item) => (
                <Link 
                  key={item.href}
                  href={item.href} 
                  className="text-foreground hover:text-primary px-3 py-2 rounded-md text-sm font-medium transition-colors"
                >
                  {item.label}
                </Link>
              ))}
            </div>
          </div>

          {/* Right side - You can add additional buttons here */}
          <div className="flex items-center">
            {/* Add theme toggle or other buttons here */}
          </div>
        </div>
      </div>

      {/* Mobile menu dropdown */}
      <AnimatePresence>
        {isOpen && (
          <motion.div 
            className="md:hidden overflow-hidden"
            initial={{ height: 0, opacity: 0 }}
            animate={{ height: "auto", opacity: 1 }}
            exit={{ height: 0, opacity: 0 }}
            transition={{ duration: 0.3, ease: "easeInOut" }}
          >
            <motion.div 
              className="px-2 pt-2 pb-3 space-y-1 sm:px-3 bg-background/95 backdrop-blur-md border-b border-border/50"
              initial={{ y: -20 }}
              animate={{ y: 0 }}
              exit={{ y: -20 }}
              transition={{ duration: 0.3, ease: "easeInOut" }}
            >
              {navItems.map((item, index) => (
                <motion.div
                  key={item.href}
                  initial={{ x: -20, opacity: 0 }}
                  animate={{ x: 0, opacity: 1 }}
                  transition={{ delay: index * 0.1 }}
                >
                  <Link 
                    href={item.href} 
                    className="text-foreground hover:text-primary block px-3 py-2 rounded-md text-base font-medium transition-colors"
                    onClick={() => setIsOpen(false)}
                  >
                    {item.label}
                  </Link>
                </motion.div>
              ))}
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>
    </nav>
  )
}
```

### Step 2: Add Theme Toggle (Optional)

If you want to include a theme toggle, create `components/ThemeToggle.tsx`:

```tsx
'use client'

import { useEffect, useState } from 'react'
import { Moon, Sun } from 'lucide-react'
import { useTheme } from 'next-themes' // or your theme provider
import { Button } from '@/components/ui/button'

export function ThemeToggle() {
  const { theme, setTheme } = useTheme()
  const [mounted, setMounted] = useState(false)

  useEffect(() => {
    setMounted(true)
  }, [])

  if (!mounted) {
    return null
  }

  return (
    <Button
      variant="ghost"
      size="icon"
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
      className="bg-background border border-border hover:bg-accent"
    >
      <Sun className="h-[1.2rem] w-[1.2rem] rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-[1.2rem] w-[1.2rem] rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
      <span className="sr-only">Toggle theme</span>
    </Button>
  )
}
```

Then import and add it to your Navigation component:

```tsx
import { ThemeToggle } from '@/components/ThemeToggle'

// In the Navigation component, within the right-side div:
<div className="flex items-center">
  <ThemeToggle />
</div>
```

### Step 3: Use the Navigation in Your Layout

In your root layout or app component:

```tsx
// app/layout.tsx or pages/_app.tsx
import Navigation from '@/components/Navigation'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <Navigation />
        <main className="pt-16"> {/* Add padding-top to account for fixed navbar */}
          {children}
        </main>
      </body>
    </html>
  )
}
```

## Customization Options

### 1. Change Animation Timing
Adjust the stagger effect by modifying the delay in the mobile menu items:

```tsx
transition={{ delay: index * 0.1 }} // Change 0.1 to increase/decrease stagger
```

### 2. Customize Colors
Modify the Tailwind classes to change colors:

```tsx
// Change text colors
className="text-blue-600 hover:text-blue-800"

// Change background
className="bg-white/90 backdrop-blur-md"
```

### 3. Add Icons to Menu Items
Use lucide-react icons for menu items:

```tsx
import { Home, User, Settings, Mail } from 'lucide-react'

const navItems = [
  { href: '/', label: 'Home', icon: Home },
  { href: '/about', label: 'About', icon: User },
  // ...
]

// In the render:
<Link href={item.href} className="flex items-center gap-2">
  <item.icon className="h-4 w-4" />
  {item.label}
</Link>
```

### 4. Add External Links
For external links (like RSVP links), use anchor tags:

```tsx
<motion.a 
  href="https://external-link.com" 
  target="_blank" 
  rel="noopener noreferrer"
  className="text-foreground hover:text-primary block px-3 py-2"
  onClick={() => setIsOpen(false)}
>
  External Link
</motion.a>
```

### 5. Conditional Menu Items
Show/hide menu items based on conditions:

```tsx
const showAdminMenu = userRole === 'admin'

{showAdminMenu && (
  <Link href="/admin">Admin Panel</Link>
)}
```

## Animation Breakdown

### Hamburger to X Animation
The hamburger icon uses SVG path animations with Framer Motion:
- **pathLength**: Animates drawing of the SVG path from 0 to 1
- **rotate**: Rotates the entire SVG 90 degrees when transitioning
- **AnimatePresence**: Enables exit animations when switching between states

### Mobile Menu Animation
The dropdown uses multiple animation layers:
1. **Container height**: Animates from 0 to auto height
2. **Content slide**: Slides down with y-axis animation
3. **Staggered items**: Each menu item enters with a delay

## Common Gotchas & Solutions

### Issue 1: Menu appears behind content
**Solution**: Ensure proper z-index on the nav element:
```tsx
className="fixed top-0 w-full z-50"
```

### Issue 2: Theme toggle doesn't work
**Solution**: Make sure you have a theme provider set up:
```bash
npm install next-themes
```

Then wrap your app with the theme provider.

### Issue 3: Animations feel janky
**Solution**: Use GPU-accelerated properties:
- Use `transform` instead of `top/left`
- Add `will-change-transform` for heavy animations
- Ensure Framer Motion is properly installed

### Issue 4: Mobile menu doesn't close on route change
**Solution**: Add an effect to close menu on route change:
```tsx
import { usePathname } from 'next/navigation'

const pathname = usePathname()

useEffect(() => {
  setIsOpen(false)
}, [pathname])
```

## Testing Checklist

- [ ] Hamburger menu appears only on mobile (< 768px)
- [ ] Desktop menu appears only on larger screens (≥ 768px)
- [ ] Hamburger animates smoothly to X and back
- [ ] Mobile menu slides down smoothly
- [ ] Menu items have staggered entrance animation
- [ ] Clicking menu items closes the mobile menu
- [ ] Theme toggle works (if implemented)
- [ ] Backdrop blur effect is visible
- [ ] Menu is accessible via keyboard navigation

## Accessibility Considerations

1. **Keyboard Navigation**: Ensure all interactive elements are keyboard accessible
2. **Screen Readers**: Add proper ARIA labels
3. **Focus Management**: Trap focus within mobile menu when open
4. **Escape Key**: Allow closing menu with Escape key

```tsx
useEffect(() => {
  const handleEscape = (e: KeyboardEvent) => {
    if (e.key === 'Escape') setIsOpen(false)
  }
  
  if (isOpen) {
    document.addEventListener('keydown', handleEscape)
    return () => document.removeEventListener('keydown', handleEscape)
  }
}, [isOpen])
```

## Performance Tips

1. **Lazy Load Framer Motion**: Consider dynamic imports for Framer Motion if bundle size is a concern
2. **Memoize Navigation Items**: Use `useMemo` if navigation items are computed
3. **Optimize Re-renders**: Use `React.memo` if the navigation receives props

## Conclusion

This mobile navbar implementation provides a smooth, professional user experience with minimal dependencies. The combination of shadcn/ui's Button component and Framer Motion's animation capabilities creates a polished navigation system that works seamlessly across devices.

Feel free to customize the animations, colors, and structure to match your project's design system!