# BEUSmartPrep — BEU Syllabus Dataset

Structured JSON dataset of **Bihar Engineering University (BEU)** B.Tech engineering syllabi, branch codes, semesters, subject credits, and unit-wise course topics.

> **Looking for the full Android application?**
> Check out **BeuWallah** on the [Google Play Store](https://play.google.com/store/apps/details?id=in.gecgtech.beuwallah_syllabusmockapp) for Previous Year Questions (PYQs), notes, syllabus, results, and test series. *(The Android application source code is maintained privately.)*

---

## Repository Contents

```text
BEUSmartPrep/
├── data.json     # Structured BEU B.Tech branch, semester, subject, and unit syllabus data
├── LICENSE       # MIT License
└── README.md     # Repository documentation
```

---

## Data Schema (`data.json`)

The dataset is organized hierarchically by engineering branch, semester, and subject:

```json
{
  "<Branch Name>": {
    "code": "ae",
    "description": "Aeronautical Engineering",
    "semesters": [
      null,
      {
        "subjects": {
          "subject1": {
            "credits": 3,
            "name": "Engineering Chemistry",
            "syllabus": {
              "unit1": "...",
              "unit2": "..."
            },
            "videoLink": ""
          }
        }
      }
    ]
  }
}
```

---

## Usage Examples

### JavaScript / Node.js

```javascript
import fs from 'fs';

const data = JSON.parse(fs.readFileSync('./data.json', 'utf8'));
const branches = Object.keys(data);
console.log('Available branches:', branches);
```

### Python

```python
import json

with open('data.json', 'r', encoding='utf-8') as f:
    data = json.load(f)

print('Available branches:', list(data.keys()))
```

---

## Author

**Suman Anand**
- LinkedIn: [linkedin.com/in/suman-beuwallah](https://www.linkedin.com/in/suman-beuwallah/)
- GitHub: [github.com/sumanand](https://github.com/sumanand)
- Email: [sumanshk13@gmail.com](mailto:sumanshk13@gmail.com)

## License

Licensed under the [MIT License](LICENSE).
