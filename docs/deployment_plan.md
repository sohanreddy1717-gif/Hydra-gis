# HydraGIS — Deployment Plan
## BBMP Bengaluru · Pre-Monsoon 2026

---

## Phase 1 — Pilot with BBMP (March–April 2026)

**Objective:** Validate system output with BBMP SWD engineers. Calibrate NDMA weights against updated 2023–2024 flood incident data.

### Deliverables
- Ward risk scores reviewed by BBMP SWD team for 243 wards
- Micro-hotspot coordinates cross-checked with field inspection reports
- CHANGES.md updated with any calibration adjustments
- FastAPI backend deployed on BBMP internal server (on-premises or AWS Mumbai)

### Infrastructure
| Component | Spec | Cost Estimate |
|---|---|---|
| API server | AWS t3.medium (2 vCPU, 4GB RAM) | ₹3,500/month |
| GIS storage | S3 bucket for GeoJSON + DEM + hotspot files | ₹500/month |
| Database | PostgreSQL RDS (ward scores, backtest results) | ₹2,000/month |
| Dashboard | Streamlit Cloud or EC2 t3.small | ₹1,500/month |

**Total Phase 1: ~₹7,500/month**

---

## Phase 2 — IMD Rainfall Feed Integration (May 2026)

**Objective:** Connect the `pipeline/rainfall_forecast.py` module to a live IMD / OpenWeatherMap API. Enable dynamic risk score updates when a monsoon warning is issued.

### Deliverables
- OpenWeatherMap API key configured (or IMD MOSDAC API)
- `GET /forecast/rainfall` endpoint live and returning 72-hour forecast
- Risk scores auto-refreshed every 6 hours during monsoon season (June–September)
- SMS alert integration for BBMP ward officers in CRITICAL wards (Twilio or MSG91)

### Architecture Change
```
IMD / OWM API
    ↓
rainfall_forecast.py (72h aggregation)
    ↓
ward_pipeline.py (adjust_risk_for_forecast)
    ↓
FastAPI /predict endpoint
    ↓
Dashboard (live update) + SMS alerts (CRITICAL wards)
```

### Infrastructure additions
| Component | Spec | Cost Estimate |
|---|---|---|
| IMD API / OWM Pro | Weather data subscription | ₹8,000/month |
| Celery + Redis | Background task queue for forecast refresh | ₹1,500/month |
| SMS gateway | MSG91 (5,000 SMS/month for CRITICAL/HIGH wards) | ₹2,500/month |

**Total Phase 2 additions: ~₹12,000/month**

---

## Phase 3 — Citywide Operational Deployment (June 2026)

**Objective:** Full 243-ward live monitoring dashboard accessible to all BBMP ward engineers and KSNDMC officials. Post-monsoon backtest update (October 2026).

### Deliverables
- Production dashboard at `hydragis.bbmp.gov.in` (or subdomain)
- Role-based access: ward engineer / zonal officer / BBMP commissioner view
- Daily risk score refresh during monsoon season (June–September)
- Automated PDF report generation post-monsoon
- KSNDMC data sharing agreement for annual flood incident records
- Post-monsoon backtest update (October 2026) to recalibrate model

### API Endpoints (Production)
| Endpoint | Description |
|---|---|
| `GET /predict/{ward_name}` | Current risk score + risk factors |
| `GET /forecast/rainfall` | 72-hour rainfall forecast (IMD/OWM) |
| `POST /simulate` | Flood depth simulation for rainfall_mm |
| `GET /hotspots/{ward_name}` | Micro-hotspots for a ward |
| `GET /deployment/plan` | Full resource allocation plan |
| `GET /validation/backtest` | Backtest results vs BBMP records |
| `GET /report/generate` | Generate PDF report |

### Infrastructure (Full Production)
| Component | Spec | Cost Estimate |
|---|---|---|
| API server | AWS t3.large (auto-scaled) | ₹7,000/month |
| GIS storage | S3 + CloudFront CDN | ₹1,500/month |
| Database | PostgreSQL RDS Multi-AZ | ₹5,000/month |
| Dashboard | EC2 t3.medium + Nginx | ₹3,000/month |
| IMD API | OWM Pro subscription | ₹8,000/month |
| SMS + monitoring | MSG91 + CloudWatch | ₹3,500/month |

**Total Phase 3: ~₹28,000/month (~₹3.4 lakh/year)**

---

## Impact Estimate

| Metric | Value |
|---|---|
| Avg annual flood damage (Bengaluru 2019–2022) | ₹262 crore |
| % damage from CRITICAL/HIGH 11 wards | ~60% |
| Targeted pre-deployment lead time | 30+ days |
| Estimated damage reduction in priority wards | 20–35%* |
| Estimated annual saving | ₹30–55 crore* |

*Based on NDMA early warning effectiveness studies (NDMA 2020). Conservative estimate.

---

## Defensible Claims Summary

> "HydraGIS gives BBMP a 30-day head start on the 11 wards that cause ~60% of Bengaluru's flood damage — shifting response from reactive to predictive, at a citywide operational cost under ₹30,000/month."

---

*HydraGIS v2.0 · NDMA Urban Flood Risk Index Methodology 2010 · March 2026*
