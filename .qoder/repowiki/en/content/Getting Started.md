# Getting Started

<cite>
**Referenced Files in This Document**
- [index.html](file://index.html)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Quick Setup](#quick-setup)
4. [Understanding the Project Structure](#understanding-the-project-structure)
5. [Browser Requirements and Compatibility](#browser-requirements-and-compatibility)
6. [Viewing the Live Demo Locally](#viewing-the-live-demo-locally)
7. [Common Setup Issues and Troubleshooting](#common-setup-issues-and-troubleshooting)
8. [Next Steps](#next-steps)

## Introduction
This guide helps you set up and run your personal portfolio website locally on your computer. The project is a single HTML file that uses modern web technologies and external resources loaded from CDNs. By the end of this guide, you'll have the site running in your browser and understand how everything works.

## Prerequisites
Before you begin, ensure you have:
- A modern web browser installed (see Browser Requirements below)
- An active internet connection to load external resources from CDNs
- A way to open the HTML file in your browser (most operating systems support this natively)

Important note: The portfolio website relies on external resources loaded from CDNs. These include:
- Tailwind CSS framework (used for styling)
- Placeholder images from Unsplash
- Avatar service from DiceBear
- Social media icons

All of these resources are loaded dynamically when the page loads, so your browser must be able to connect to the internet to display the complete site.

**Section sources**
- [index.html](file://index.html#L7-L7)

## Quick Setup
Setting up the portfolio website is straightforward:

1. **Save the file locally**
   - Right-click on the index.html file in your browser and select "Save As..."
   - Choose a location on your computer (e.g., Desktop or Documents folder)
   - Save the file with its original name

2. **Open in your browser**
   - Navigate to the saved location on your computer
   - Double-click the index.html file to open it in your default browser
   - Alternatively, right-click the file and choose "Open with" → your preferred browser

3. **Verify the setup**
   - The page should load completely with all styling, images, and interactive elements
   - You should see the navigation bar, hero section, portfolio showcase, timeline, contact form, and footer

That's it! You now have a fully functional portfolio website running locally on your machine.

## Understanding the Project Structure
The portfolio website follows a minimal, single-file architecture:

```
portfolio/
├── index.html          # Main website file (348 lines)
└── README.md           # Optional documentation file
```

Key characteristics:
- **Single HTML file**: Everything is contained in one file with embedded CSS and JavaScript
- **External dependencies**: Uses CDN-hosted libraries and resources
- **Responsive design**: Built with Tailwind CSS for mobile-first responsiveness
- **Interactive elements**: Includes JavaScript for navigation, animations, and form handling

The index.html file contains:
- Complete HTML structure with semantic sections
- Embedded CSS for animations and custom styles
- JavaScript for mobile menu, form handling, and scroll effects
- All necessary content for a professional portfolio website

**Section sources**
- [index.html](file://index.html#L1-L348)

## Browser Requirements and Compatibility
The portfolio website is designed to work with modern browsers. Here are the recommended browsers and their minimum versions:

### Recommended Browsers
- Google Chrome (latest version)
- Mozilla Firefox (latest version)
- Microsoft Edge (latest version)
- Safari (latest version)

### Minimum Compatibility Notes
- **JavaScript ES6+**: Uses modern JavaScript features including arrow functions and template literals
- **CSS Grid and Flexbox**: Responsive layout requires modern CSS support
- **Intersection Observer API**: Used for scroll animations
- **Fetch API**: Used for form submission handling

### Known Limitations
- Internet Explorer is not supported
- Very old browsers (pre-2015) may not render correctly
- Some older mobile browsers may have limited animation support

## Viewing the Live Demo Locally
Follow these steps to view the complete portfolio demonstration:

1. **Ensure internet connectivity**
   - The site requires an active internet connection to load external resources
   - Without internet, you'll see basic HTML but missing styles and images

2. **Open the file**
   - Double-click index.html to launch in your browser
   - The page will automatically load all external resources from CDNs

3. **Explore the site**
   - Use the navigation bar to move between sections
   - Try the contact form to see form validation and submission handling
   - Scroll through the timeline to see animated entries
   - Test the mobile menu on smaller screens

4. **Verify all features work**
   - Navigation links should smoothly scroll to sections
   - Mobile menu should toggle on small screens
   - Form should show success messages when submitted
   - Timeline items should animate as you scroll

## Common Setup Issues and Troubleshooting

### Issue 1: Blank Page or Missing Styles
**Symptoms**: The page loads but looks unstyled or partially styled
**Causes**: 
- No internet connection during initial load
- CDN blocking or slow connections
- Browser caching issues

**Solutions**:
- Ensure you have an active internet connection
- Refresh the page multiple times to bypass temporary CDN issues
- Clear your browser cache and reload the page
- Try opening the file in an incognito/private browsing mode

### Issue 2: Images Not Loading
**Symptoms**: Portfolio images appear as broken links
**Causes**:
- Unsplash CDN restrictions
- Network connectivity issues
- Content blockers

**Solutions**:
- Wait a few minutes and refresh the page
- Try accessing from a different network
- Check if your firewall or antivirus is blocking external requests
- Consider replacing placeholder images with your own assets

### Issue 3: Mobile Menu Not Working
**Symptoms**: The hamburger menu doesn't open on mobile devices
**Causes**:
- JavaScript disabled in browser
- Cached version of the page

**Solutions**:
- Enable JavaScript in your browser settings
- Hard refresh (Ctrl+F5) to bypass cache
- Try a different browser to isolate the issue

### Issue 4: Form Submission Issues
**Symptoms**: Form submits but nothing happens
**Causes**:
- No internet connection for form processing
- JavaScript errors preventing form handling

**Solutions**:
- Check your internet connection
- Open browser developer tools (F12) to check for JavaScript errors
- Verify that the form elements have proper IDs and names

### Issue 5: Slow Loading Times
**Symptoms**: Page takes a long time to load
**Causes**:
- Slow internet connection
- CDN server latency
- Large external resources

**Solutions**:
- Wait for the page to fully load (some resources may take time)
- Try loading during off-peak hours
- Consider hosting images locally for faster loading

### Issue 6: Security Warnings
**Symptoms**: Browser warnings about mixed content or security
**Causes**:
- Loading HTTP resources on HTTPS pages
- Corporate network restrictions

**Solutions**:
- Load the file locally (file:// protocol) instead of through a web server
- Check your corporate firewall settings
- Use a different network if possible

## Next Steps
Once you've successfully run the portfolio website locally, consider these enhancements:

### Local Development Options
- **Static hosting**: Serve the file from a local web server for better performance
- **CDN alternatives**: Replace external CDNs with local copies for offline development
- **Build tools**: Add a build process to optimize and minify resources

### Customization Ideas
- Replace placeholder images with your own photos
- Customize the color scheme and branding
- Add your personal information and projects
- Integrate with your GitHub/GitLab profiles
- Add analytics tracking

### Advanced Features
- Implement offline support using service workers
- Add PWA capabilities for app-like behavior
- Include social media sharing functionality
- Add dark/light theme toggle
- Implement SEO optimization

Remember to keep backups of your customized version and test thoroughly across different browsers and devices before deploying publicly.