# HTML to PPTX Converter

Convert HTML documents and web content directly into professional PowerPoint presentations. This tool intelligently parses HTML structure and transforms it into well-formatted PPTX slides.

## Features

- Converts HTML strings and files to PPTX presentations
- Intelligent HTML structure parsing with automatic slide creation
- Support for rich formatting: headings, paragraphs, lists, tables, images, and hyperlinks
- Multiple built-in themes: Professional, Modern, Creative, Minimalist
- Customizable fonts, colors, and slide dimensions
- Image embedding from local files and URLs
- Table preservation with automatic styling
- Text formatting support: bold, italic, code blocks
- Extensible API for advanced customization

## Installation

### Requirements

- Python 3.7 or higher
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/html-to-pptx.git
cd html-to-pptx
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Optional: Install development dependencies for testing:
```bash
pip install -r requirements-dev.txt
```

## Quick Start

### Basic Usage

Convert an HTML string to PPTX:

```python
from html_to_pptx import HTMLToPPTX

converter = HTMLToPPTX()
html_content = """
<h1>My Presentation</h1>
<p>Welcome to the presentation</p>
<h2>First Section</h2>
<ul>
  <li>First point</li>
  <li>Second point</li>
  <li>Third point</li>
</ul>
"""

converter.convert(html_content, output_file='presentation.pptx')
```

### Convert HTML File

```python
converter.convert_file('document.html', 'output.pptx')
```

### Using Themes

Apply a built-in theme:

```python
converter = HTMLToPPTX(theme='modern')
converter.convert(html_content, output_file='modern_presentation.pptx')
```

Available themes: `professional`, `modern`, `creative`, `minimalist`

### Custom Styling

```python
converter = HTMLToPPTX(
    theme='professional',
    font_name='Arial',
    title_font_size=44,
    body_font_size=18,
    accent_color='#FF5733',
    title_color='#1F3A93'
)
converter.convert(html_content, output_file='custom_presentation.pptx')
```

## Documentation

For detailed usage, configuration options, and advanced features, see:

- [SKILL.md](SKILL.md) - Complete skill documentation with API reference
- [examples/](examples/) - Example HTML files and generated presentations
- [docs/themes.md](docs/themes.md) - Theme customization guide
- [docs/tables.md](docs/tables.md) - Advanced table configuration
- [docs/api-reference.md](docs/api-reference.md) - Full API reference

## Supported HTML Elements

| Element | Behavior |
|---------|----------|
| `<h1>` | Creates new slide with title |
| `<h2>`, `<h3>` | Section headers or subtitles |
| `<p>` | Body text paragraph |
| `<ul>`, `<ol>` | Bulleted and numbered lists |
| `<li>` | List items with nesting support |
| `<img>` | Embedded images |
| `<table>` | Formatted tables |
| `<tr>`, `<td>`, `<th>` | Table rows and cells |
| `<strong>`, `<b>` | Bold text |
| `<em>`, `<i>` | Italic text |
| `<code>` | Code formatting |
| `<a>` | Hyperlinks |
| `<hr>` | Slide break |

## Project Structure

```
html-to-pptx/
├── html_to_pptx/
│   ├── __init__.py
│   ├── converter.py           # Main HTMLToPPTX class
│   ├── parser.py              # HTML parsing logic
│   ├── slide_builder.py       # Slide construction
│   └── themes.py              # Theme definitions
├── examples/
│   ├── basic_example.html
│   ├── advanced_example.html
│   └── README.md
├── docs/
│   ├── themes.md
│   ├── tables.md
│   └── api-reference.md
├── tests/
│   ├── test_converter.py
│   ├── test_parser.py
│   └── test_slide_builder.py
├── SKILL.md                    # Anthropic skill documentation
├── README.md
├── requirements.txt
├── requirements-dev.txt
├── LICENSE
└── .gitignore
```

## Examples

### Example 1: Simple Presentation

```python
from html_to_pptx import HTMLToPPTX

html = """
<h1>Sales Report Q4 2024</h1>
<p>Annual performance summary</p>

<h2>Revenue Growth</h2>
<ul>
  <li>Q1: 2.5M</li>
  <li>Q2: 3.1M</li>
  <li>Q3: 3.8M</li>
  <li>Q4: 4.2M</li>
</ul>

<h2>Market Expansion</h2>
<p>We entered three new markets this year.</p>
"""

converter = HTMLToPPTX(theme='professional')
converter.convert(html, output_file='sales_report.pptx')
```

### Example 2: With Images

```python
html = """
<h1>Product Showcase</h1>

<h2>Featured Product</h2>
<img src="product.png" alt="Our new product">
<p>State-of-the-art design and functionality</p>
"""

converter = HTMLToPPTX(theme='modern')
converter.convert(html, output_file='product_showcase.pptx')
```

### Example 3: With Tables

```python
html = """
<h1>Quarterly Metrics</h1>

<h2>Performance Data</h2>
<table>
  <tr>
    <th>Metric</th>
    <th>2023</th>
    <th>2024</th>
  </tr>
  <tr>
    <td>Revenue</td>
    <td>10M</td>
    <td>15.1M</td>
  </tr>
  <tr>
    <td>Customers</td>
    <td>500</td>
    <td>750</td>
  </tr>
</table>
"""

converter = HTMLToPPTX(theme='professional')
converter.convert(html, output_file='metrics.pptx')
```

See [examples/](examples/) for more complete examples.

## Configuration

### Slide Dimensions

```python
converter = HTMLToPPTX(
    slide_width=10,      # inches
    slide_height=7.5     # inches
)
```

Standard sizes:
- Standard (4:3): 10" x 7.5"
- Widescreen (16:9): 10" x 5.625"
- Custom: Set any width and height

### Typography

```python
converter = HTMLToPPTX(
    font_name='Calibri',
    title_font_size=44,
    body_font_size=18
)
```

### Colors

```python
converter = HTMLToPPTX(
    title_color='#1F3A93',      # Hex color
    body_color='#333333',
    accent_color='#FF5733'
)
```

## Testing

Run the test suite:

```bash
pytest tests/
```

Run tests with coverage:

```bash
pytest --cov=html_to_pptx tests/
```

Generate an HTML coverage report:

```bash
pytest --cov=html_to_pptx --cov-report=html tests/
```

## Performance

Conversion speed depends on HTML complexity and image sizes:

- Simple document (< 5 slides): ~200ms
- Medium document (5-20 slides): ~500ms
- Complex document with images (20+ slides): ~1-3 seconds

Optimize performance by:
- Reducing image file sizes before conversion
- Limiting number of images per slide
- Using smaller HTML documents
- Pre-processing HTML to remove unnecessary elements

## Troubleshooting

### Problem: Images not appearing in output

**Solution**: Verify image paths are correct and accessible. Use absolute paths for reliability:

```python
html = '<img src="/absolute/path/to/image.png">'
converter.convert(html, 'output.pptx')
```

### Problem: Text overflowing slides

**Solution**: Reduce font sizes or break content across multiple slides:

```python
converter = HTMLToPPTX(body_font_size=14)
```

### Problem: Table formatting looks incorrect

**Solution**: Refer to [docs/tables.md](docs/tables.md) for advanced table configuration.

### Problem: HTML parsing errors

**Solution**: Ensure HTML is well-formed. Use BeautifulSoup to clean HTML:

```python
from bs4 import BeautifulSoup

with open('messy.html') as f:
    soup = BeautifulSoup(f, 'html.parser')
    clean_html = str(soup)

converter.convert(clean_html, 'output.pptx')
```

## Limitations

- CSS styling is not supported; use HTML semantic markup for formatting
- JavaScript-rendered content is not captured
- Complex CSS layouts may not convert correctly
- SVG images are rasterized
- Custom fonts require installation on viewing systems
- Very large documents may impact performance

## Contributing

Contributions are welcome. Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Write tests for new functionality
4. Ensure all tests pass: `pytest`
5. Submit a pull request

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) file for details.

## Support

For issues, questions, or suggestions:

- Open an issue on GitHub
- Check [SKILL.md](SKILL.md) for detailed documentation
- See [examples/](examples/) for usage patterns

## Changelog

### Version 1.0.0 (Initial Release)

- HTML to PPTX conversion
- Multiple themes support
- Image and table embedding
- Customizable typography and colors
- Full API documentation
- Comprehensive test suite

## Acknowledgments

Built with:
- [python-pptx](https://python-pptx.readthedocs.io/) - PowerPoint file manipulation
- [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) - HTML parsing

## Roadmap

Future enhancements planned:

- [ ] CSS to inline styles converter
- [ ] Template system for custom slide designs
- [ ] Automatic slide layout optimization
- [ ] Speaker notes generation
- [ ] Animation and transition support
- [ ] Master slide customization
- [ ] Batch conversion CLI tool
- [ ] Web UI for drag-and-drop conversion

## FAQs

**Q: Can I use CSS for styling?**
A: CSS styling is not currently supported. Use HTML semantic markup (strong, em, etc.) for formatting.

**Q: What image formats are supported?**
A: JPEG, PNG, BMP, GIF, TIFF, and SVG (converted to raster). Use optimized images for best results.

**Q: Can I convert from PPTX back to HTML?**
A: This tool only supports HTML to PPTX conversion. Consider using dedicated PPTX-to-HTML libraries for reverse conversion.

**Q: Is there a command-line interface?**
A: Currently, the library is Python-only. CLI support is planned for future releases.

**Q: Can I modify the generated PPTX after conversion?**
A: Yes. Access the underlying python-pptx Presentation object via `converter.get_presentation()` for advanced modifications.

---

For more information, see [SKILL.md](SKILL.md) or visit the documentation in [docs/](docs/).
