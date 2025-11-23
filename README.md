# Risk Prioritization Matrix

> Interactive 5×5 risk heat map with scoring and visualization

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://reactjs.org/)

## 🎯 Overview

Stop managing risks in spreadsheets.The Risk Prioritization Matrix gives you an **interactive 5×5 heat map** to visually score and prioritize project risks.

### ✨ Key Features

- **5×5 Heat Map** - Visual risk matrix (Impact × Probability)
- **Color-Coded Severity** - Instant visual identification (Critical/High/Medium/Low/Very Low)
- **Add/Edit/Delete Risks** - Full CRUD operations with modal editor
- **Risk Scoring** - Automatic calculation of risk score (Impact × Probability)
- **Sorted Risk Register** - Table view sorted by severity
- **CSV Export** - Download complete risk register
- **Real-Time Updates** - Changes reflect immediately on the matrix

## 🚀 Live Demo

**Try it now:** [Risk Prioritization Matrix](https://github.com/Erickuby/portfolio-risk-matrix)

## 📊 How It Works

### Risk Scoring Formula

```
Risk Score = Impact × Probability

Where:
- Impact: 1-5 (1=Very Low, 5=Very High)
- Probability: 1-5 (1=Very Low, 5=Very High)
```

### Risk Levels

| Score Range | Risk Level | Color | Action |
|-------------|------------|-------|--------|
| 20-25 | Critical | 🔴 Red | Immediate mitigation required |
| 15-19 | High | 🟠 Orange | Develop mitigation plan |
| 10-14 | Medium | 🟡 Yellow | Monitor closely |
| 5-9 | Low | 🔵 Blue | Accept and monitor |
| 1-4 | Very Low | 🟢 Green | Accept |

## 💻 Installation

```bash
# Clone the repository
git clone https://github.com/Erickuby/portfolio-risk-matrix.git
cd portfolio-risk-matrix

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## 🔧 Usage

### Basic Usage

1. **Add a Risk** - Click "Add Risk" button
2. **Enter Details** - Name, description, impact (1-5), probability (1-5)
3. **View on Matrix** - Risk appears in appropriate cell based on score
4. **Edit** - Click on risk card or table row to edit
5. **Export** - Download complete risk register as CSV

### Integration Example

```tsx
import { RiskMatrix } from './RiskMatrix';

function App() {
  return (
    <div>
      <h1>Project Risk Management</h1>
      <RiskMatrix />
    </div>
  );
}
```

## 📈 Features in Detail

### Interactive Heat Map
- 5×5 grid showing all risk combinations
- Color intensity indicates severity
- Risks displayed as cards in their cells
- Click any risk card to edit

### Risk Register Table
- Sortable by score (default)
- Shows all risk details
- Edit and delete buttons
- Auto-updates with matrix changes

### Modal Editor
- Quick edit functionality
- Sliders for impact and probability
- Real-time score preview
- Save or cancel changes

### CSV Export
Exports complete register with:
- Risk name and description
- Impact and probability scores
- Calculated score
- Risk level classification

## 🎓 When to Use

### ✅ Use This Tool When:
- Starting a new project (risk assessment phase)
- Conducting risk review meetings
- Need to communicate risks visually to stakeholders
- Prioritizing which risks to mitigate first
- Tracking risk changes over time

### ❌ Don't Use When:
- Risks have multi-dimensional factors (use weighted scoring)
- Need complex risk correlation analysis
- Require regulatory compliance tracking
- Managing >100 risks (use dedicated RMS)

## 🛠️ Tech Stack

- **React** - UI framework
- **TypeScript** - Type safety
- **Framer Motion** - Animations
- **Lucide React** - Icons

## 📄 License

MIT License - Free for personal and commercial use.

##🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## 🔗 Related Tools

Part of the **Portfolio Intelligence** suite:

- [Monte Carlo Simulator](https://github.com/Erickuby/portfolio-monte-carlo) - Probabilistic estimation
- [Budget Burn Rate Analyzer](https://github.com/Erickuby/portfolio-burn-rate) - Budget tracking
- [EVM Calculator](https://github.com/Erickuby/portfolio-evm-calculator) - Earned value metrics
- [Three-Point PERT Estimator](https://github.com/Erickuby/portfolio-pert-estimator) - Batch estimation

## ⭐ Show Your Support

Star this repo if it helped you manage risks better!

---

**Built with ❤️ for Project Managers by [@Erickuby](https://github.com/Erickuby)**
