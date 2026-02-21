# Customization Guide

<cite>
**Referenced Files in This Document**
- [index.html](file://index.html)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This guide explains how to customize your personal portfolio website built with HTML, Tailwind CSS, and vanilla JavaScript. It covers replacing profile information, modifying project descriptions, updating timeline entries, changing contact details, adjusting styling and responsive breakpoints, adding new portfolio projects, updating social media links, modifying the hero section, changing the DiceBear avatar, integrating custom images, and JavaScript customization points for form handling, animations, and navigation behavior. Best practices are included to preserve functionality while making design changes.

## Project Structure
The entire portfolio is implemented in a single HTML file with embedded styles and scripts. There are no external dependencies except Tailwind CSS loaded from CDN. The site is organized into distinct sections: navigation, hero, works, timeline, contact form, and footer.

```mermaid
graph TB
A["index.html<br/>Root HTML file"] --> B["Navigation<br/>Top bar with desktop/mobile menus"]
A --> C["Hero Section<br/>Profile image, headline, tagline, buttons"]
A --> D["Works Section<br/>Project cards with images and tags"]
A --> E["Timeline Section<br/>Vertical timeline with items"]
A --> F["Contact Section<br/>Form with validation and success feedback"]
A --> G["Footer<br/>Social links and copyright"]
A --> H["Tailwind CSS<br/>CDN import"]
A --> I["Inline Styles<br/>Smooth scrolling and timeline animations"]
A --> J["Inline Scripts<br/>Mobile menu, form handling, timeline observer, scroll effects"]
```

**Diagram sources**
- [index.html](file://index.html#L1-L348)

**Section sources**
- [index.html](file://index.html#L1-L348)

## Core Components
Below are the primary areas you will customize, along with precise locations in the HTML file:

- Navigation bar and mobile menu
  - Desktop links and mobile toggle button
  - Mobile menu visibility behavior
  - References: [index.html](file://index.html#L25-L55)

- Hero section (profile and headline)
  - Profile image (DiceBear avatar)
  - Headline and tagline
  - Call-to-action buttons
  - References: [index.html](file://index.html#L58-L70)

- Works section (portfolio projects)
  - Grid layout and project cards
  - Image placeholders and hover effects
  - Technology tags and links
  - References: [index.html](file://index.html#L73-L131)

- Timeline section
  - Vertical axis and timeline items
  - Year badges and content blocks
  - Animation trigger class and intersection observer
  - References: [index.html](file://index.html#L134-L218)

- Contact section
  - Form fields (name, email, message)
  - Submit button and success message
  - References: [index.html](file://index.html#L221-L259)

- Footer and social links
  - Social icons and links
  - Copyright notice
  - References: [index.html](file://index.html#L262-L277)

- Inline styles and scripts
  - Smooth scrolling and timeline animation CSS
  - Mobile menu, form handling, timeline observer, and scroll effects JavaScript
  - References: [index.html](file://index.html#L8-L21), [index.html](file://index.html#L279-L345)

**Section sources**
- [index.html](file://index.html#L25-L55)
- [index.html](file://index.html#L58-L70)
- [index.html](file://index.html#L73-L131)
- [index.html](file://index.html#L134-L218)
- [index.html](file://index.html#L221-L259)
- [index.html](file://index.html#L262-L277)
- [index.html](file://index.html#L8-L21)
- [index.html](file://index.html#L279-L345)

## Architecture Overview
The site uses a static HTML structure with Tailwind utility classes for styling and vanilla JavaScript for interactivity. The JavaScript handles:
- Mobile menu toggle and closing behavior
- Form submission with simulated processing and success feedback
- Scroll-triggered timeline animations using IntersectionObserver
- Dynamic navigation shadow effect on scroll

```mermaid
sequenceDiagram
participant U as "User"
participant N as "Navigation Bar"
participant M as "Mobile Menu"
participant F as "Contact Form"
participant S as "Success Message"
participant T as "Timeline Items"
participant O as "IntersectionObserver"
U->>N : Click menu icon
N->>M : Toggle visibility class
U->>F : Fill and submit form
F->>F : Prevent default submit
F->>S : Show success message
F->>F : Reset form fields
F->>S : Auto-hide after delay
U->>T : Scroll down
O->>T : Observe items
T->>O : Trigger visibility class when intersecting
```

**Diagram sources**
- [index.html](file://index.html#L280-L345)

**Section sources**
- [index.html](file://index.html#L280-L345)

## Detailed Component Analysis

### Personalizing Content
Follow these steps to replace content across the site:

- Replace profile information in the hero section
  - Update the profile image URL and alt text
  - Modify the headline and tagline
  - Adjust the call-to-action buttons’ destinations
  - References: [index.html](file://index.html#L61), [index.html](file://index.html#L63-L68)

- Modify project descriptions in the works section
  - Change project titles, descriptions, and technology tags
  - Replace image URLs with your own assets
  - Update “View details” links
  - References: [index.html](file://index.html#L80-L94), [index.html](file://index.html#L97-L111), [index.html](file://index.html#L114-L128)

- Update timeline entries
  - Add or remove timeline items
  - Update years, titles, and descriptions
  - Maintain the alternating layout and year badges
  - References: [index.html](file://index.html#L144-L157), [index.html](file://index.html#L160-L170), [index.html](file://index.html#L173-L186), [index.html](file://index.html#L189-L200), [index.html](file://index.html#L202-L215)

- Change contact details and form labels
  - Update field labels and placeholders
  - Modify the success message text
  - References: [index.html](file://index.html#L227-L246), [index.html](file://index.html#L255-L257)

- Update social media links in the footer
  - Replace the href attributes with your profiles
  - Keep the SVG icons intact
  - References: [index.html](file://index.html#L264-L274)

- Changing the DiceBear avatar
  - Update the seed parameter in the DiceBear URL to change the avatar appearance
  - Replace the entire URL with your own image if preferred
  - References: [index.html](file://index.html#L61)

- Integrating custom images
  - Replace image URLs in the works section with your own hosted images
  - Ensure consistent aspect ratios and sizes for grid layout
  - References: [index.html](file://index.html#L82), [index.html](file://index.html#L99), [index.html](file://index.html#L116)

Best practices:
- Keep image URLs absolute or relative to the site root
- Test responsiveness by resizing the browser window
- Validate form fields remain required where applicable

**Section sources**
- [index.html](file://index.html#L61-L68)
- [index.html](file://index.html#L80-L128)
- [index.html](file://index.html#L144-L215)
- [index.html](file://index.html#L227-L257)
- [index.html](file://index.html#L264-L274)

### Styling Customization with Tailwind CSS
You can adjust the visual theme and layout by editing Tailwind utility classes. The site uses a consistent indigo accent color across interactive elements and hover states.

- Color scheme modifications
  - Accent color: update indigo shades used for buttons, links, and badges
  - Backgrounds: adjust neutral tones for body, sections, and footer
  - Text colors: modify gray shades for headings and paragraphs
  - References: [index.html](file://index.html#L23), [index.html](file://index.html#L25-L37), [index.html](file://index.html#L58), [index.html](file://index.html#L78-L94), [index.html](file://index.html#L100-L111), [index.html](file://index.html#L118-L128), [index.html](file://index.html#L134), [index.html](file://index.html#L221), [index.html](file://index.html#L262-L277)

- Responsive breakpoint adjustments
  - Desktop vs. mobile layouts are controlled by md: and lg: prefixes
  - Navigation collapses below md: width
  - Works grid switches from 1 column (mobile) to 2 at md: and 3 at lg:
  - Timeline content alternates sides at md: breakpoint
  - References: [index.html](file://index.html#L32-L37), [index.html](file://index.html#L48-L53), [index.html](file://index.html#L78), [index.html](file://index.html#L141), [index.html](file://index.html#L144-L157), [index.html](file://index.html#L160-L170), [index.html](file://index.html#L173-L186), [index.html](file://index.html#L189-L200), [index.html](file://index.html#L202-L215)

- Typography and spacing
  - Adjust font sizes and weights for headings and paragraphs
  - Modify padding and margin utilities for sections and cards
  - References: [index.html](file://index.html#L59-L69), [index.html](file://index.html#L75-L76), [index.html](file://index.html#L136-L137), [index.html](file://index.html#L223-L224)

Best practices:
- Prefer Tailwind utilities over inline styles for consistency
- Use semantic color names (e.g., indigo) to maintain cohesive branding
- Test breakpoints across devices to ensure readability and usability

**Section sources**
- [index.html](file://index.html#L23-L37)
- [index.html](file://index.html#L58-L69)
- [index.html](file://index.html#L78-L128)
- [index.html](file://index.html#L134-L215)
- [index.html](file://index.html#L221-L259)
- [index.html](file://index.html#L262-L277)

### Adding New Portfolio Projects
To add more projects to the works section:
- Duplicate an existing project card container
- Update the image URL and alt text
- Modify the title, description, and technology tags
- Adjust the “View details” link
- Maintain the grid class structure for responsive layout
- References: [index.html](file://index.html#L78-L129)

Best practices:
- Keep project images optimized for web (compressed, appropriate resolution)
- Ensure consistent hover effects and transitions
- Use concise, descriptive titles and tags

**Section sources**
- [index.html](file://index.html#L78-L129)

### JavaScript Customization Points
The site’s interactivity is handled by inline scripts. Customize behavior by editing the following sections:

- Mobile menu toggle and close behavior
  - Toggle visibility class on click
  - Close menu when clicking any navigation link
  - References: [index.html](file://index.html#L280-L293)

- Form handling
  - Prevent default submit, log form data, show success message, reset form, auto-hide success message after delay
  - References: [index.html](file://index.html#L295-L314)

- Timeline animation
  - Configure intersection observer thresholds and margins
  - Add/remove items to observe
  - References: [index.html](file://index.html#L316-L332)

- Navigation scroll effect
  - Toggle shadow class based on scroll position
  - References: [index.html](file://index.html#L334-L344)

Best practices:
- Preserve event listeners and DOM selectors when adding/removing elements
- Keep animation delays and thresholds aligned with content density
- Validate that new elements are observed by the IntersectionObserver

**Section sources**
- [index.html](file://index.html#L280-L345)

## Dependency Analysis
The site relies on Tailwind CSS loaded from CDN and uses native browser APIs (FormData, IntersectionObserver, DOM manipulation). There are no build tools or external libraries.

```mermaid
graph TB
H["index.html"] --> T["Tailwind CSS CDN"]
H --> J["Vanilla JavaScript<br/>DOM, Events, FormData, IntersectionObserver"]
```

**Diagram sources**
- [index.html](file://index.html#L7)
- [index.html](file://index.html#L279-L345)

**Section sources**
- [index.html](file://index.html#L7)
- [index.html](file://index.html#L279-L345)

## Performance Considerations
- Images
  - Use modern formats (WebP) and compression
  - Lazy-load images if the number of projects grows significantly
  - References: [index.html](file://index.html#L82), [index.html](file://index.html#L99), [index.html](file://index.html#L116)

- JavaScript
  - Keep scripts minimal and avoid heavy computations
  - Debounce scroll events if extending navigation effects
  - References: [index.html](file://index.html#L334-L344)

- CSS
  - Avoid unnecessary utility classes to reduce bundle size
  - Consolidate repeated styles into reusable components if the site grows

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:

- Navigation menu does not open or close
  - Verify the menu button and mobile menu IDs match the script selectors
  - Ensure the visibility class toggles correctly
  - References: [index.html](file://index.html#L280-L293)

- Form submission does nothing
  - Confirm the form ID matches the script selector
  - Check that preventDefault is called and success message is shown
  - References: [index.html](file://index.html#L295-L314)

- Timeline items do not animate
  - Ensure items have the timeline-item class and observer targets
  - Adjust threshold or rootMargin if items appear too early or late
  - References: [index.html](file://index.html#L316-L332)

- Navigation shadow not appearing on scroll
  - Verify the scroll listener and class addition/removal logic
  - References: [index.html](file://index.html#L334-L344)

- Social links not clickable
  - Update the href attributes to your profiles
  - Keep the anchor wrappers intact
  - References: [index.html](file://index.html#L264-L274)

**Section sources**
- [index.html](file://index.html#L280-L345)
- [index.html](file://index.html#L264-L274)

## Conclusion
This portfolio template is designed for simplicity and customization. By editing content in the HTML sections and Tailwind classes, you can tailor the site to your brand. Use the JavaScript customization points to fine-tune interactivity while preserving core functionality. Follow the best practices to maintain performance and responsiveness across devices.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Reference: Where to Edit
- Navigation links and logo text: [index.html](file://index.html#L29), [index.html](file://index.html#L32-L37), [index.html](file://index.html#L48-L53)
- Hero profile image, headline, tagline, buttons: [index.html](file://index.html#L61), [index.html](file://index.html#L63-L68)
- Works projects (images, titles, descriptions, tags): [index.html](file://index.html#L82), [index.html](file://index.html#L99), [index.html](file://index.html#L116), [index.html](file://index.html#L86-L94), [index.html](file://index.html#L103-L111), [index.html](file://index.html#L119-L128)
- Timeline items (years, titles, descriptions): [index.html](file://index.html#L151), [index.html](file://index.html#L166), [index.html](file://index.html#L180), [index.html](file://index.html#L196), [index.html](file://index.html#L209)
- Contact form labels, placeholders, success message: [index.html](file://index.html#L227-L246), [index.html](file://index.html#L255-L257)
- Footer social links: [index.html](file://index.html#L264-L274)
- Inline styles (smooth scrolling, timeline animation): [index.html](file://index.html#L8-L21)
- JavaScript (mobile menu, form, timeline, scroll): [index.html](file://index.html#L280-L345)

[No sources needed since this section aggregates references without analyzing specific files]