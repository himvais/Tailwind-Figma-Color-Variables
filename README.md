# 🎨 Tailwind Colors for Figma

Import the complete **Tailwind CSS color palette** into Figma as native variables with just one drag-and-drop!

[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-38bdf8?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Figma](https://img.shields.io/badge/Figma-Variables-a259ff?style=flat&logo=figma&logoColor=white)](https://figma.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## ✨ Features

- 🎯 **244 Color Variables** - Complete Tailwind CSS color palette
- 🌈 **22 Color Families** - From Slate to Rose, plus neutrals
- 📊 **11 Shades Each** - 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950
- 🔗 **Organized Structure** - Colors grouped with slash notation (`red/500`)
- ⚡ **One-Click Import** - Drag, drop, done
- 🎨 **DTCG Compliant** - Follows W3C Design Tokens Community Group format
- 🆓 **100% Free** - Open source and ready to use

---

## 🚀 Quick Start

### 1. Download the JSON file
Download [`tailwind-colors-figma-final.json`](./tailwind-colors-figma-final.json) from this repository.

### 2. Import to Figma
1. Open Figma and navigate to any file
2. Open the **Variables** modal (Local variables section in right sidebar)
3. Click **"Create collection"** or select an existing one
4. **Drag and drop** the JSON file into the Variables modal
5. Done! 🎉

---

## 🎨 Color Families Included

<table>
<tr>
<td>

**Grays**
- Slate
- Gray
- Zinc
- Neutral
- Stone

</td>
<td>

**Colors**
- Red
- Orange
- Amber
- Yellow
- Lime

</td>
<td>

**More Colors**
- Green
- Emerald
- Teal
- Cyan
- Sky

</td>
<td>

**Blues & Purples**
- Blue
- Indigo
- Violet
- Purple
- Fuchsia

</td>
<td>

**Pinks**
- Pink
- Rose

**Base**
- Black
- White

</td>
</tr>
</table>

---

## 📖 Usage in Figma

Once imported, you can use these variables throughout your designs:

### Apply to Fills
1. Select any layer
2. Click the fill color
3. Choose **Variables** tab
4. Select your desired Tailwind color (e.g., `blue/500`)

### Apply to Text
1. Select text layer
2. Click text color
3. Choose from Tailwind variables

### Use in Styles
Create color styles that reference these variables for consistent theming across your design system.

### Example Variable Structure
```
slate/50    → #f8fafc
slate/100   → #f1f5f9
slate/500   → #64748b
blue/400    → #60a5fa
blue/500    → #3b82f6
red/600     → #dc2626
```

---

## 🛠️ Technical Details

### File Format
The JSON file follows the [DTCG (Design Tokens Community Group)](https://www.designtokens.org/) specification, which is the W3C standard for design tokens.

### Color Format
Each color includes:
- **Type**: `color`
- **Color Space**: `srgb`
- **Components**: RGB values (0-1 range)
- **Alpha**: Transparency (always 1 for these colors)
- **Hex**: Hexadecimal color code

### Example Token Structure
```json
{
  "blue/500": {
    "$type": "color",
    "$value": {
      "colorSpace": "srgb",
      "components": [0.231, 0.510, 0.965],
      "alpha": 1,
      "hex": "#3b82f6"
    }
  }
}
```

---

## 🎯 Use Cases

### Design Systems
Build a robust design system with colors that match your development framework exactly.

### Web App Design
Design interfaces that translate perfectly to Tailwind CSS code.

### Prototyping
Quickly prototype with industry-standard colors that developers already know.

### Consistency
Ensure perfect color consistency between design and code.

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

- 🐛 Report bugs
- 💡 Suggest new features
- 🔧 Submit pull requests
- ⭐ Star this repo if you find it useful!

---

## 📝 Version History

### v1.0.0 (2026)
- Initial release
- Complete Tailwind CSS v4 color palette
- DTCG-compliant format
- All 244 color variables

---

## 🙏 Acknowledgments

- **Tailwind CSS Team** - For the beautiful color palette
- **Figma Team** - For native variable support and DTCG import
- **W3C DTCG** - For standardizing design token formats

---

## 📄 License

MIT License - feel free to use in personal and commercial projects.

---

## 🔗 Resources

- [Tailwind CSS Colors Documentation](https://tailwindcss.com/docs/colors)
- [Figma Variables Documentation](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma)
- [DTCG Specification](https://www.designtokens.org/)

---

<div align="center">

**Made with ❤️ for designers and developers**

If this helped you, consider giving it a ⭐!

</div>
