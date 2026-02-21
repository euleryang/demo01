# Content Customization

<cite>
**Referenced Files in This Document**
- [index.html](file://index.html)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Profile Information Customization](#profile-information-customization)
4. [Project Portfolio Customization](#project-portfolio-customization)
5. [Timeline Experience Customization](#timeline-experience-customization)
6. [Contact Form Customization](#contact-form-customization)
7. [Social Media and Footer Customization](#social-media-and-footer-customization)
8. [Avatar Image Customization](#avatar-image-customization)
9. [Formatting Guidelines](#formatting-guidelines)
10. [Best Practices](#best-practices)

## Introduction

This guide provides comprehensive instructions for personalizing your portfolio website content. The portfolio is built with a modern, responsive design using Tailwind CSS and includes sections for profile information, project showcase, professional timeline, contact form, and social media integration. This document explains how to modify each content block while maintaining proper HTML structure and responsive design.

## Project Structure

The portfolio consists of seven main content sections, each designed for easy customization:

```mermaid
graph TB
A[index.html] --> B[Navigation Bar]
A --> C[Hero Profile Section]
A --> D[Projects Showcase]
A --> E[Timeline Experience]
A --> F[Contact Form]
A --> G[Footer Section]
B --> B1[Logo Navigation]
B --> B2[Desktop Menu]
B --> B3[Mobile Menu]
C --> C1[Profile Avatar]
C --> C2[Name Text]
C --> C3[Bio Description]
D --> D1[Project Cards]
D --> D2[Technology Tags]
E --> E1[Timeline Items]
E --> E2[Experience Dates]
F --> F1[Form Fields]
F --> F2[Success Message]
G --> G1[Social Links]
G --> G2[Copyright Text]
```

**Diagram sources**
- [index.html](file://index.html#L24-L55)
- [index.html](file://index.html#L57-L70)
- [index.html](file://index.html#L72-L131)
- [index.html](file://index.html#L133-L218)
- [index.html](file://index.html#L220-L259)
- [index.html](file://index.html#L261-L277)

**Section sources**
- [index.html](file://index.html#L24-L277)

## Profile Information Customization

### Profile Avatar Replacement

The profile avatar is generated using the DiceBear API service. To change your avatar:

1. **Locate the avatar image tag:**
   ```html
   <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=Felix" alt="头像" class="w-32 h-32 mx-auto rounded-full border-4 border-white shadow-lg">
   ```

2. **Change the seed parameter value:**
   - Current seed: `seed=Felix`
   - New example: `seed=YourName`
   - Different avatar styles: `avataaars`, `adventurer`, `initials`

3. **Replace with custom image:**
   - Upload your image to a hosting service
   - Replace the entire `src` attribute with your image URL
   - Ensure image dimensions match the existing CSS classes

### Name and Bio Text Modification

The hero section contains two primary text elements:

1. **Main Heading (Name):**
   ```html
   <h1 class="text-4xl md:text-5xl font-bold text-gray-800 mb-4">你好，我是开发者</h1>
   ```
   - Change the text content between the `<h1>` tags
   - Modify the class attributes to adjust styling if needed

2. **Bio Description:**
   ```html
   <p class="text-lg md:text-xl text-gray-600 mb-8 max-w-2xl mx-auto">热爱技术，专注于 Web 开发与用户体验设计</p>
   ```
   - Update the paragraph text content
   - Adjust the `max-w-2xl` class if you need wider text wrapping

**Section sources**
- [index.html](file://index.html#L57-L70)

## Project Portfolio Customization

### Project Card Structure

Each project card follows a consistent structure with four main components:

```mermaid
flowchart TD
A[Project Card Container] --> B[Image Container]
A --> C[Content Area]
A --> D[Technology Tags]
A --> E[View Details Link]
B --> B1[Project Image]
B --> B2[Hover Effect Overlay]
C --> C1[Project Title]
C --> C2[Project Description]
D --> D1[Technology Tag 1]
D --> D2[Technology Tag 2]
D --> D3[Additional Tags]
```

**Diagram sources**
- [index.html](file://index.html#L78-L94)
- [index.html](file://index.html#L96-L111)
- [index.html](file://index.html#L113-L128)

### Individual Project Customization Steps

#### Step 1: Locate Project Card Structure
Find the project card template in the HTML structure. There are three identical card structures that you can modify independently.

#### Step 2: Modify Project Image
Replace the image URL in the `src` attribute:
```html
<img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=400&h=250&fit=crop" alt="项目1" class="w-full h-48 object-cover group-hover:scale-105 transition-transform duration-300">
```

#### Step 3: Update Project Title
Modify the text content within the `<h3>` tags:
```html
<h3 class="text-xl font-semibold mb-2">电商平台</h3>
```

#### Step 4: Customize Project Description
Update the paragraph text:
```html
<p class="text-gray-600 mb-4">基于 Vue.js 构建的现代化电商解决方案</p>
```

#### Step 5: Modify Technology Tags
Each project displays technology tags using colored badges. Update the tag text and colors:
```html
<span class="px-3 py-1 bg-indigo-100 text-indigo-600 text-sm rounded-full">Vue</span>
<span class="px-3 py-1 bg-green-100 text-green-600 text-sm rounded-full">Node.js</span>
```

#### Step 6: Update View Details Link
Modify the link destination and text:
```html
<a href="#" class="inline-block mt-4 text-indigo-600 hover:text-indigo-800 font-medium">查看详情 &rarr;</a>
```

**Section sources**
- [index.html](file://index.html#L72-L131)

## Timeline Experience Customization

### Timeline Item Structure

The timeline consists of five main experience entries with a consistent pattern:

```mermaid
sequenceDiagram
participant Timeline as Timeline Container
participant Item1 as Timeline Item 1
participant Item2 as Timeline Item 2
participant Item3 as Timeline Item 3
Timeline->>Item1 : Create timeline item
Item1->>Item1 : Add date badge
Item1->>Item1 : Add content section
Item1->>Item1 : Add vertical marker
Timeline->>Item2 : Create timeline item
Item2->>Item2 : Add date badge
Item2->>Item2 : Add content section
Item2->>Item2 : Add vertical marker
Timeline->>Item3 : Create timeline item
Item3->>Item3 : Add date badge
Item3->>Item3 : Add content section
Item3->>Item3 : Add vertical marker
```

**Diagram sources**
- [index.html](file://index.html#L139-L157)
- [index.html](file://index.html#L159-L170)
- [index.html](file://index.html#L172-L186)

### Timeline Entry Customization Process

#### Step 1: Locate Timeline Container
Find the timeline container structure:
```html
<div class="max-w-4xl mx-auto px-4">
    <h2 class="text-3xl md:text-4xl font-bold text-center mb-4">学习历程</h2>
    <p class="text-gray-600 text-center mb-12">我的成长之路</p>
    
    <div class="relative">
        <!-- Timeline axis -->
        <div class="absolute left-4 md:left-1/2 transform md:-translate-x-px h-full w-0.5 bg-indigo-200"></div>
        
        <!-- Timeline items go here -->
    </div>
</div>
```

#### Step 2: Modify First Timeline Item
Update the content within the first timeline item:
```html
<!-- Timeline Item 1 -->
<div class="timeline-item relative flex items-center mb-8">
    <div class="hidden md:block w-1/2 pr-8 text-right">
        <h3 class="text-xl font-semibold text-gray-800">开始编程之旅</h3>
        <p class="text-gray-600 mt-2">学习 HTML、CSS、JavaScript 基础，完成第一个网页项目</p>
    </div>
    <div class="absolute left-4 md:left-1/2 transform -translate-x-1/2 w-4 h-4 bg-indigo-600 rounded-full border-4 border-white shadow"></div>
    <div class="ml-12 md:ml-0 md:w-1/2 md:pl-8">
        <span class="inline-block px-3 py-1 bg-indigo-100 text-indigo-600 text-sm rounded-full mb-2">2020</span>
        <div class="md:hidden">
            <h3 class="text-xl font-semibold text-gray-800">开始编程之旅</h3>
            <p class="text-gray-600 mt-2">学习 HTML、CSS、JavaScript 基础，完成第一个网页项目</p>
        </div>
    </div>
</div>
```

#### Step 3: Customize Date Badge
Modify the year displayed in the date badge:
```html
<span class="inline-block px-3 py-1 bg-indigo-100 text-indigo-600 text-sm rounded-full mb-2">2020</span>
```

#### Step 4: Update Experience Title
Change the main title text:
```html
<h3 class="text-xl font-semibold text-gray-800">深入前端框架</h3>
```

#### Step 5: Modify Experience Description
Update the detailed description:
```html
<p class="text-gray-600 mt-2">掌握 Vue.js 和 React，参与多个实战项目开发</p>
```

#### Step 6: Repeat for Additional Items
Follow the same pattern for timeline items 2-5, updating the year, title, and description for each experience.

**Section sources**
- [index.html](file://index.html#L133-L218)

## Contact Form Customization

### Form Field Customization

The contact form contains three main input fields and a submit button:

```mermaid
flowchart TD
A[Contact Form Container] --> B[Name Field]
A --> C[Email Field]
A --> D[Message Field]
A --> E[Submit Button]
A --> F[Success Message]
B --> B1[Label: 姓名]
B --> B2[Input Type: text]
C --> C1[Label: 邮箱]
C --> C2[Input Type: email]
D --> D1[Label: 留言]
D --> D2[Textarea: 5 rows]
E --> E1[Button Text: 发送留言]
F --> F1[Success Message Text]
```

**Diagram sources**
- [index.html](file://index.html#L226-L252)
- [index.html](file://index.html#L254-L257)

### Form Field Modification Steps

#### Step 1: Locate Form Structure
Find the form container and field definitions:
```html
<form id="contact-form" class="space-y-6">
    <!-- Form fields go here -->
</form>
```

#### Step 2: Customize Name Field
Modify the name field label and placeholder:
```html
<div>
    <label for="name" class="block text-sm font-medium text-gray-700 mb-2">姓名</label>
    <input type="text" id="name" name="name" required
           class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent transition"
           placeholder="请输入您的姓名">
</div>
```

#### Step 3: Modify Email Field
Update the email field label and placeholder:
```html
<div>
    <label for="email" class="block text-sm font-medium text-gray-700 mb-2">邮箱</label>
    <input type="email" id="email" name="email" required
           class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent transition"
           placeholder="请输入您的邮箱">
</div>
```

#### Step 4: Customize Message Field
Modify the message field label and placeholder:
```html
<div>
    <label for="message" class="block text-sm font-medium text-gray-700 mb-2">留言</label>
    <textarea id="message" name="message" rows="5" required
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent transition resize-none"
              placeholder="请输入您的留言内容"></textarea>
</div>
```

#### Step 5: Update Submit Button
Change the submit button text:
```html
<button type="submit"
        class="w-full bg-indigo-600 text-white py-3 px-6 rounded-lg hover:bg-indigo-700 transition font-medium">
    发送留言
</button>
```

#### Step 6: Customize Success Message
Modify the success message text:
```html
<div id="success-message" class="hidden mt-6 p-4 bg-green-100 text-green-700 rounded-lg text-center">
    感谢您的留言！我会尽快回复您。
</div>
```

**Section sources**
- [index.html](file://index.html#L220-L259)

## Social Media and Footer Customization

### Social Media Links

The footer contains three social media icons with customizable links:

```mermaid
graph LR
A[Footer Container] --> B[Social Media Icons]
B --> C[GitHub Icon]
B --> D[LinkedIn Icon]
B --> E[Twitter Icon]
C --> C1[GitHub Link]
D --> D1[LinkedIn Link]
E --> E1[Twitter Link]
A --> F[Copyright Text]
```

**Diagram sources**
- [index.html](file://index.html#L261-L277)

### Social Media Link Modification

#### Step 1: Locate Social Media Container
Find the social media icon container:
```html
<div class="flex justify-center space-x-6 mb-4">
    <a href="#" class="hover:text-indigo-400 transition">
        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
    </a>
    <!-- Additional social media links -->
</div>
```

#### Step 2: Update GitHub Link
Replace the GitHub link URL:
```html
<a href="https://github.com/yourusername" class="hover:text-indigo-400 transition">
    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">...</svg>
</a>
```

#### Step 3: Modify LinkedIn Link
Update the LinkedIn link URL:
```html
<a href="https://linkedin.com/in/yourusername" class="hover:text-indigo-400 transition">
    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">...</svg>
</a>
```

#### Step 4: Customize Twitter Link
Change the Twitter link URL:
```html
<a href="https://twitter.com/yourusername" class="hover:text-indigo-400 transition">
    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">...</svg>
</a>
```

#### Step 5: Update Copyright Text
Modify the copyright notice:
```html
<p class="text-gray-400">&copy; 2024 我的主页. All rights reserved.</p>
```

**Section sources**
- [index.html](file://index.html#L261-L277)

## Avatar Image Customization

### DiceBear Avatar Customization

The portfolio uses the DiceBear API for generating avatars. Here's how to customize avatar appearance:

#### Changing the Avatar Seed Value

The avatar seed determines the unique avatar characteristics:
```html
<img src="https://api.dicebear.com/7.x/avataaars/svg?seed=Felix" alt="头像" class="w-32 h-32 mx-auto rounded-full border-4 border-white shadow-lg">
```

**Seed Value Options:**
- Current: `seed=Felix`
- Examples: `seed=John`, `seed=Alice`, `seed=Developer`, `seed=Portfolio`

#### Selecting Different Avatar Styles

DiceBear offers various avatar styles. Replace the style in the URL:
```html
<!-- Current style: avataaars -->
https://api.dicebear.com/7.x/avataaars/svg?seed=YourName

<!-- Alternative styles: -->
https://api.dicebear.com/7.x/adventurer/svg?seed=YourName
https://api.dicebear.com/7.x/initials/svg?seed=YourName
https://api.dicebear.com/7.x/bottts/svg?seed=YourName
```

#### Using Custom Images

To use your own image instead of DiceBear avatars:

1. **Upload your image** to an image hosting service
2. **Replace the entire image tag** with your custom URL:
   ```html
   <img src="https://yourdomain.com/path/to/your-avatar.jpg" alt="头像" class="w-32 h-32 mx-auto rounded-full border-4 border-white shadow-lg">
   ```
3. **Ensure proper image dimensions** match the existing CSS classes
4. **Test image loading** in different browsers and devices

#### Avatar Style Classes

The avatar maintains its styling through Tailwind CSS classes:
- `w-32 h-32`: Sets width and height
- `rounded-full`: Creates circular avatar shape
- `border-4 border-white`: Adds white border
- `shadow-lg`: Provides shadow effect

**Section sources**
- [index.html](file://index.html#L60-L61)

## Formatting Guidelines

### Maintaining Proper HTML Structure

When customizing content, follow these formatting guidelines:

#### Preserve Essential Attributes
- Keep all `id` attributes for navigation and JavaScript functionality
- Maintain `class` attributes for Tailwind CSS styling
- Preserve `alt` attributes for accessibility

#### Text Content Structure
- **Headings**: Use semantic heading tags (`<h1>`, `<h2>`, `<h3>`) appropriately
- **Paragraphs**: Use `<p>` tags for descriptive text
- **Lists**: Use `<ul>` and `<li>` for bullet points when needed
- **Links**: Use `<a>` tags with proper `href` attributes

#### Responsive Design Considerations
- Maintain the grid layout structure for projects
- Preserve spacing classes (`mb-4`, `mt-2`, etc.)
- Keep responsive breakpoints (`md:`, `lg:` prefixes)
- Ensure proper container widths (`max-w-6xl`, `max-w-2xl`)

#### Accessibility Best Practices
- Include meaningful `alt` text for images
- Use proper heading hierarchy
- Maintain sufficient color contrast
- Ensure form labels are associated with inputs

**Section sources**
- [index.html](file://index.html#L57-L70)
- [index.html](file://index.html#L72-L131)
- [index.html](file://index.html#L133-L218)
- [index.html](file://index.html#L220-L259)
- [index.html](file://index.html#L261-L277)

## Best Practices

### Content Organization Tips

#### Consistent Naming Conventions
- Use descriptive names for navigation links
- Maintain consistent terminology across sections
- Keep date formats uniform in timeline entries

#### Content Quality Standards
- Write concise and engaging descriptions
- Use professional language appropriate for your field
- Proofread all text content before deployment
- Test content readability on different screen sizes

#### Performance Considerations
- Optimize image sizes for web delivery
- Use efficient CSS classes instead of inline styles
- Minimize unnecessary HTML elements
- Consider lazy loading for images if needed

#### Maintenance Guidelines
- Keep content updates organized chronologically
- Document major content changes
- Test cross-browser compatibility regularly
- Monitor form functionality and success messages

### Troubleshooting Common Issues

#### Navigation Problems
- Ensure anchor links match section IDs
- Verify mobile menu functionality works correctly
- Check that navigation remains visible on scroll

#### Form Issues
- Confirm all required fields are properly validated
- Test form submission functionality
- Verify success message appears correctly
- Ensure form resets after successful submission

#### Responsive Design Issues
- Test layout on mobile, tablet, and desktop screens
- Verify timeline items stack properly on small screens
- Check that project cards maintain proper alignment
- Ensure social media icons remain centered

#### Image Loading Problems
- Verify DiceBear API URLs are accessible
- Test custom image URLs in different browsers
- Ensure fallback text is present for failed loads
- Check image dimensions meet CSS requirements

By following these customization guidelines and best practices, you can effectively personalize your portfolio website while maintaining its professional appearance and functionality.