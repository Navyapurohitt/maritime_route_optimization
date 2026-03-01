# Smart-India-Hackathon-2024  
### Creovate's Submission for SIH'24  

# 🚢 Ship Routing Optimization System

A full-stack Ship Routing Optimization System built to improve maritime navigation accuracy and enable adaptive route planning for shipping operations. The system combines advanced algorithms with environmental data integration to generate optimized ship routes, resulting in improved travel efficiency and reduced operational costs.

---

## 🚢 Overview

This project tackles the complex problem of ship route optimization by delivering a comprehensive solution that integrates intelligent routing algorithms with real-time environmental datasets. While primarily focused on the Indian Ocean region, the system is designed to scale and adapt for global maritime usage.

---

## ✨ Key Features

- 🧭 **Advanced Routing Algorithm:** Utilizes the Isochrone A* algorithm to compute optimal navigation paths considering time and environmental constraints  
- 📡 **Environmental Data Integration:** Incorporates live oceanographic and weather data (currents, waves, winds) to improve routing precision  
- 🌊 **Ocean Grid Processing:** Implements structured maritime data handling for accurate path computation  
- ⚡ **Efficiency Improvement:** Achieved approximately 13% enhancement in travel efficiency through optimized planning  
- 💰 **Operational Cost Reduction:** Minimizes fuel usage and associated shipping expenses  
- 🖥️ **Full-Stack Design:** Web-based interface integrated with a robust backend processing system  

---

## 🛠️ Technical Stack

### Backend
- **Python** – Core routing and processing engine  
- **Flask** – REST API framework  
- **Pandas** – Data transformation and analysis  
- **Xarray** – GRIB file processing  
- **GeoPandas** – Geospatial data handling  

### Frontend
- **Tauri.js** – Desktop application framework  
- **React** – User interface development  
- **Vite.js** – Development and build tool  

### Data Formats
- **GRIB** – Meteorological and oceanographic datasets  
- **Shapefiles** – Geographic boundary representations  
- **JSON** – Configuration and port-related data  

---

## 🏗️ System Architecture

```
┌─────────────────┐    HTTP/API    ┌──────────────────┐
│   Frontend      │◄──────────────►│    Backend       │
│   (Tauri.js)    │                │    (Flask)       │
│                 │                │                  │
│ • User Interface│                │ • Route Engine   │
│ • Visualization │                │ • Data Handling  │
│ • Map Display   │                │ • API Services   │
└─────────────────┘                └──────────────────┘
                                            │
                                            ▼
                                   ┌──────────────────┐
                                   │   Data Sources   │
                                   │                  │
                                   │ • GRIB Files     │
                                   │ • Shapefiles     │
                                   │ • Ship Data      │
                                   │ • Port Info      │
                                   └──────────────────┘
```

The platform follows a client-server architecture:

- **Frontend:** Handles user voyage inputs and visual route display  
- **Backend:** Executes routing logic using Isochrone A* and processes environmental datasets  
- **Data Layer:** Manages real-time forecasts and geospatial information  

---

## 🎯 Problem Statement

**Original Challenge:** Develop a fast and adaptable algorithm for optimal maritime routing  

The shipping sector faces multiple optimization challenges:

- Significant dependency on fossil fuels and rising operational costs  
- Requirement to balance fuel efficiency, time, safety, and comfort  
- Rapidly changing weather conditions demanding dynamic adjustments  
- Limited publicly accessible optimization systems for the Indian Ocean  

This system addresses these concerns by offering a structured routing framework that improves voyage time, operational safety, and fuel efficiency.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+  
- Node.js 16+  
- Rust (for Tauri)  

### Installation

#### Clone the repository
```
git clone https://github.com/yourusername/ship-routing-optimization.git
cd ship-routing-optimization
```

### Backend Setup
```
cd backend
pip install -r requirements.txt
```

### Frontend Setup
```
cd frontend
npm install
```

### Running the Application

#### Start Backend Server
```
cd backend
python app.py
```

#### Launch Frontend
```
cd frontend
npm run tauri dev
```

---

## 📊 Data Sources

- **Environmental Data:** INCOIS OSF Portal (surface currents & wave forecasts)  
- **Weather Data:** Surface wind forecasts from INCOIS  
- **Supplementary Data:** Provided through INCOIS collaboration  

---

## 🎥 Resources

- Visualizing the Optimal Ship Routing Problem  
- Further Insights into Ship Routing  

---

## 🏢 Project Information

- **Organization:** Ministry of Earth Sciences  
- **Department:** Indian National Center for Ocean Information Services (INCOIS)  
- **Category:** Software  
- **Theme:** Transportation & Logistics  
- **Problem Statement ID:** 1658  

---

## 🙏 Acknowledgments

- Indian National Center for Ocean Information Services (INCOIS)  
- Ministry of Earth Sciences, Government of India  
- Contributors and the open-source community  
