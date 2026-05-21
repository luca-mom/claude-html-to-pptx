---
name: html-to-pptx
description: "Convert HTML content into formatted PowerPoint presentations. Use this skill whenever a user wants to transform HTML documents, web pages, or HTML-structured content into PPTX slide decks. Triggers include: converting HTML to presentation format, creating slides from HTML markup, transforming web content into PowerPoint, or any request to convert HTML files into .pptx output. Handle both raw HTML strings and HTML files as input sources."
compatibility: "Requires python-pptx, html.parser, and optionally BeautifulSoup4 for advanced HTML parsing"
---

# HTML to PPTX Converter

A skill for transforming HTML content into well-formatted PowerPoint presentations.

## Overview

This skill enables conversion of HTML documents into professional PPTX presentations. It intelligently parses HTML structure and maps it to PowerPoint elements, handling various HTML elements and creating visually coherent slides.

## Supported Conversions

| HTML Element | Maps To |
|--------------|---------|
| `<h1>`, `<h2>`, `<h3>` | Slide titles and section headers |
| `<p>`, `<div>` | Text content and body paragraphs |
| `<ul>`, `<ol>` | Bulleted and numbered lists |
| `<img>` | Embedded images |
| `<table>` | Presentation tables |
| `<hr>` | Slide breaks |
| `<strong>`, `<em>`, `<code>` | Text formatting |
| `<a>` | Hyperlinks |

## Quick Start

### Converting HTML String to PPTX

```python
from html_to_pptx import HTMLToPPTX

converter = HTMLToPPTX()
html_content = """
<h1>My Presentation</h1>
<p>Welcome to the presentation</p>
<h2>Section 1</h2>
<ul>
  <li>First point</li>
  <li>Second point</li>
</ul>
"""

converter.convert(html_content, output_file='presentation.pptx')
```

### Converting HTML File to PPTX

```python
converter.convert_file(input_file='document.html', output_file='presentation.pptx')
```

### Custom Configuration

```python
converter = HTMLToPPTX(
    theme='professional',
    slide_width=10,  # inches
    slide_height=7.5,  # inches
    font_name='Calibri',
    title_font_size=44,
    body_font_size=18
)
converter.convert(html_content, output_file='presentation.pptx')
```

## Core Concepts

### HTML Structure Parsing

The converter analyzes your HTML structure to:
- Identify logical slide boundaries (h1 tags create new slides by default)
- Nest content hierarchy (h2/h3 become subtitles or bullet levels)
- Preserve formatting intent from HTML markup

### Slide Creation Rules

1. **Title Slides**: Top-level headings create new slide titles
2. **Content Grouping**: Content between headings groups onto slides
3. **Automatic Breaks**: Horizontal rules (`<hr>`) explicitly break to new slides
4. **List Handling**: Nested lists become indented bullet points

### Theme System

Built-in themes control overall presentation appearance:
- `modern`: Clean, minimal aesthetic with sans-serif fonts
- `professional`: Traditional corporate style
- `creative`: Colorful with accent colors and varied layouts
- `minimalist`: High contrast, bold typography
- `custom`: Define your own color palette and fonts

Read [themes.md](themes.md) for detailed theme customization.

## API Reference

### HTMLToPPTX Class

#### Constructor

```python
HTMLToPPTX(
    theme='professional',
    slide_width=10,
    slide_height=7.5,
    font_name='Calibri',
    title_font_size=44,
    body_font_size=18,
    accent_color=None,
    title_color=None,
    body_color=None
)
```

**Parameters:**
- `theme` (str): Theme preset name
- `slide_width` (float): Slide width in inches (default: 10)
- `slide_height` (float): Slide height in inches (default: 7.5)
- `font_name` (str): Default font family
- `title_font_size` (int): Font size for slide titles
- `body_font_size` (int): Font size for body text
- `accent_color` (str): Hex color for accents (e.g., '#FF5733')
- `title_color` (str): Hex color for titles
- `body_color` (str): Hex color for body text

#### Methods

**`convert(html_content, output_file)`**

Converts HTML string to PPTX file.

```python
converter.convert(
    html_content='<h1>Title</h1><p>Content</p>',
    output_file='output.pptx'
)
```

**`convert_file(input_file, output_file)`**

Converts HTML file to PPTX file.

```python
converter.convert_file(
    input_file='input.html',
    output_file='output.pptx'
)
```

**`add_slide(title, content_type='text')`**

Manually add a slide to the presentation.

```python
converter.add_slide(
    title='Custom Slide',
    content_type='text'
)
```

**`get_presentation()`**

Returns the underlying python-pptx Presentation object for advanced manipulation.

```python
prs = converter.get_presentation()
# Now use python-pptx API directly on prs
```

## Advanced Usage

### Custom HTML Processing

For complex HTML, use callbacks to customize element handling:

```python
def custom_heading_handler(element, slide):
    # Custom logic for h1, h2, etc.
    pass

converter.register_handler('h1', custom_heading_handler)
converter.convert(html_content, output_file='output.pptx')
```

### Images and Media

Images in HTML are embedded directly:

```html
<h2>With Image</h2>
<img src="path/to/image.png" alt="Description">
<p>Image caption</p>
```

Image paths can be:
- Absolute file paths: `/path/to/image.png`
- Relative paths: `images/photo.jpg` (relative to HTML file or current directory)
- URLs: `https://example.com/image.png` (downloaded and embedded)

### Tables

HTML tables are converted to PowerPoint tables with preserved formatting:

```html
<table>
  <tr><th>Column 1</th><th>Column 2</th></tr>
  <tr><td>Data 1</td><td>Data 2</td></tr>
</table>
```

Tables automatically size to fit slide width. Read [tables.md](tables.md) for detailed table configuration.

### Managing Slide Layouts

Different slide layouts for different content types:

```python
converter.set_slide_layout('title-only', 'My Title')
converter.set_slide_layout('title-content', 'Title', 'Content goes here')
converter.set_slide_layout('blank')
```

Available layouts:
- `title-only`: Title only
- `title-content`: Title with body content
- `title-two-content`: Title with two content areas
- `blank`: Empty slide

## Troubleshooting

### Issue: Images not appearing

**Solution**: Verify image paths are absolute or relative to the script's working directory. Use absolute paths for reliability.

### Issue: Text overflowing slides

**Solution**: Reduce font sizes in configuration or break content across more slides. Long content is automatically split onto multiple slides if enabled.

```python
converter = HTMLToPPTX(body_font_size=14)
```

### Issue: Table styling looks wrong

**Solution**: Read [tables.md](tables.md) for table-specific configuration options.

### Issue: HTML not parsing correctly

**Solution**: Ensure HTML is well-formed. Use BeautifulSoup to clean HTML before conversion:

```python
from bs4 import BeautifulSoup

with open('messy.html') as f:
    soup = BeautifulSoup(f, 'html.parser')
    clean_html = str(soup)

converter.convert(clean_html, output_file='output.pptx')
```

## Configuration Examples

### Professional Presentation

```python
converter = HTMLToPPTX(
    theme='professional',
    font_name='Arial',
    title_font_size=40,
    body_font_size=16,
    title_color='#1F3A93',
    body_color='#333333'
)
```

### Creative/Modern

```python
converter = HTMLToPPTX(
    theme='creative',
    font_name='Helvetica Neue',
    title_font_size=48,
    body_font_size=18,
    accent_color='#FF6B35',
    title_color='#004E89'
)
```

### Minimalist

```python
converter = HTMLToPPTX(
    theme='minimalist',
    font_name='Courier New',
    title_font_size=44,
    body_font_size=14,
    title_color='#000000',
    body_color='#555555'
)
```

## Best Practices

1. **Well-Formed HTML**: Ensure your HTML is properly structured with closing tags
2. **Semantic Markup**: Use heading tags to indicate slide boundaries
3. **Image Optimization**: Pre-compress images to reduce file size
4. **Readable Font Sizes**: Start with defaults and adjust down only if needed
5. **Content Density**: Avoid overcrowding slides; split content across multiple slides
6. **Color Contrast**: Choose accent and text colors with sufficient contrast for readability
7. **Testing**: Always preview generated PPTX files before distributing

## Dependencies

- `python-pptx>=0.6.21`: PowerPoint file manipulation
- `html.parser`: Built-in HTML parsing
- `BeautifulSoup4>=4.9.0` (optional): Advanced HTML processing

## Limitations

- CSS styling is ignored; formatting comes from HTML semantic markup
- Complex JavaScript-dependent HTML may not render correctly
- Dynamic content loaded via JavaScript is not captured
- SVG images are converted to raster format
- Custom fonts require installation on the presentation viewing system

## Further Reading

- [themes.md](themes.md) - Complete theme customization guide
- [tables.md](tables.md) - Advanced table configuration
- [api-reference.md](api-reference.md) - Complete API documentation
