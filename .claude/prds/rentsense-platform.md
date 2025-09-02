---
name: rentsense-platform
description: Comprehensive rental platform integrating ML-based rent estimation, crime mapping, transportation data, and building safety information across Taiwan
status: backlog
created: 2025-09-02T17:37:12Z
---

# PRD: RentSense - 租好房資訊平台

## Executive Summary

RentSense is a comprehensive rental information platform designed to empower renters across Taiwan with data-driven insights. Unlike traditional rental platforms focused purely on listings, RentSense integrates multiple data sources to provide holistic property evaluation including ML-based rent estimation, crime safety mapping, transportation accessibility, and comprehensive building safety assessments. The platform serves as a free public service, democratizing access to critical housing information for all Taiwanese citizens.

## Problem Statement

### What problem are we solving?
Current rental platforms in Taiwan provide basic property listings but lack comprehensive data integration that would help renters make informed decisions. Renters struggle with:
- **Information asymmetry**: Landlords have more market knowledge than renters
- **Scattered data sources**: Crime, transportation, and safety data exist in separate government databases
- **Pricing opacity**: No reliable way to assess if rent prices are reasonable
- **Safety concerns**: Difficulty evaluating neighborhood safety and building integrity
- **Transportation planning**: Complex analysis needed to understand commute implications

### Why is this important now?
- Rising rental costs across Taiwan require better price transparency
- Increasing urban density makes neighborhood selection more critical
- Government open data initiatives provide unprecedented access to relevant datasets
- ML/AI capabilities now enable sophisticated rent prediction models
- Public demand for transparent, integrated housing information tools

## User Stories

### Primary User Persona: General Public (一般社會大眾)
**Demographics**: All age groups, income levels, and family situations across Taiwan
**Tech proficiency**: Mixed - from basic smartphone users to tech-savvy professionals
**Goals**: Find suitable, fairly-priced rental properties in safe, convenient locations

#### Core User Journeys

**Journey 1: Rent Price Validation**
- User inputs property details (location, size, features)
- System provides ML-predicted reasonable rent range
- User compares with actual asking price
- **Acceptance Criteria**: 
  - Model accuracy within 10% of actual rent 80% of time
  - Prediction includes confidence interval
  - Clear explanation of factors influencing price

**Journey 2: Comprehensive Area Assessment**
- User searches by location or rent budget
- System displays integrated map showing:
  - Predicted rent ranges by area
  - Crime incident overlays
  - MRT/transportation accessibility scores
  - Building safety ratings
- **Acceptance Criteria**:
  - All data layers can be toggled on/off
  - Interactive map with zoom capabilities
  - Mobile-responsive design

**Journey 3: Property Deep Dive**
- User selects specific property or area
- System provides detailed analysis:
  - Rent reasonableness assessment
  - Historical crime data (past 2 years)
  - Transportation options and commute times
  - Building permit history and safety records
- **Acceptance Criteria**:
  - Data sourced from government databases
  - Clear visualization of trends over time
  - Comparison with similar properties nearby

## Requirements

### Functional Requirements

#### Core Features
1. **ML-Based Rent Estimation Engine**
   - Train model using government real estate transaction data (實價登錄)
   - Features: building age, orientation, floor level, area size, neighborhood characteristics
   - Provide rent range predictions with confidence intervals
   - Monthly model retraining with updated data

2. **Interactive Mapping System**
   - Base map of Taiwan with county/city boundaries
   - Layered data visualization (rent, crime, transportation, safety)
   - Search functionality by address, MRT station, or area name
   - Mobile-responsive map interface

3. **Crime Safety Analysis**
   - Integration with police crime statistics database
   - Crime incident mapping with type categorization
   - Safety scores by neighborhood
   - Trend analysis showing improvement/deterioration over time

4. **Transportation Accessibility**
   - MRT station proximity and walking times
   - Bus route coverage analysis
   - Future transportation development plans
   - Commute time calculations to major business districts

5. **Building Safety Assessment**
   - Building permit and inspection history
   - Fire safety compliance records
   - Structural safety ratings
   - Age-based risk assessment

6. **Search and Filtering System**
   - Search by rent budget range
   - Geographic filtering (county, city, district)
   - Combined filtering across all data dimensions
   - Sort results by various criteria

#### Secondary Features
7. **User Account System (Optional)**
   - Save search preferences
   - Bookmark properties/areas
   - Basic user profiles (non-critical)

8. **Data Export Capabilities**
   - Export search results to PDF/Excel
   - Generate area comparison reports
   - Share specific property analyses

### Non-Functional Requirements

#### Performance
- Page load times < 3 seconds on 4G networks
- Map rendering < 5 seconds for full Taiwan view
- ML prediction response < 2 seconds
- Support 1000+ concurrent users during peak hours

#### Data Accuracy & Freshness
- Government data sync monthly (10th of each month)
- ML model retraining quarterly minimum
- Crime data update frequency matches police release schedule
- Transportation data reflects current service status

#### Security & Privacy
- No personal rental history storage
- Anonymous usage analytics only
- HTTPS encryption for all data transmission
- Compliance with Taiwan Personal Data Protection Act

#### Scalability
- Horizontal scaling capability for increased traffic
- Database optimization for large dataset queries
- CDN support for map tiles and static resources
- API rate limiting to prevent abuse

## Success Criteria

### Measurable Outcomes
- **Adoption**: 10,000+ monthly active users within 6 months
- **Accuracy**: Rent predictions within 15% of actual prices for 75% of cases
- **Coverage**: Complete data coverage for all Taiwan counties/cities
- **Usage**: Average session duration > 5 minutes
- **Value**: User survey satisfaction score > 4.0/5.0

### Key Metrics & KPIs
- Monthly active users (MAU)
- Page views per session
- Rent prediction accuracy rate
- Data freshness metrics (time since last update)
- Geographic usage distribution
- Mobile vs desktop usage ratio
- Feature utilization rates

## Constraints & Assumptions

### Technical Constraints
- Dependent on government open data availability and API stability
- ML model performance limited by historical data quality
- Map rendering performance constrained by user device capabilities
- Storage costs scale with historical data retention

### Timeline Constraints
- Government data update cycles (monthly) affect real-time accuracy
- ML model development requires 2-3 months for initial training
- Full Taiwan coverage requires phased rollout approach

### Resource Constraints
- Free service model limits infrastructure budget
- Small development team (MVP approach required)
- Government data format changes require ongoing maintenance

### Key Assumptions
- Government maintains open data APIs consistently
- Real estate transaction data remains publicly available
- Users prefer comprehensive data over simplified interfaces
- Crime data correlation with rental decisions is valuable
- Free service model is sustainable long-term

## Out of Scope

### Explicitly NOT Building
- Rental property listings or booking functionality
- Direct landlord-tenant communication features
- Payment processing or transaction management
- Property management tools for landlords
- Real estate agent lead generation
- Mortgage or financing calculations
- Property investment analysis tools
- Social features (reviews, ratings, comments)
- Mobile app (web-first approach)
- Multi-language support (Chinese only initially)

### Future Considerations (Not MVP)
- Premium subscription features
- Advanced analytics dashboard
- Predictive modeling for future rent trends
- Integration with existing rental platforms
- API for third-party developers
- Neighborhood livability scores beyond safety/transport

## Dependencies

### External Dependencies
- **Government Data Sources**:
  - Ministry of Interior real estate transaction database (實價登錄)
  - National Police Agency crime statistics
  - Ministry of Transportation public transit data
  - Construction and Planning Agency building permits
- **Technical Infrastructure**:
  - Cloud hosting provider (AWS/GCP/Azure)
  - Map service provider (OpenStreetMap or Google Maps)
  - ML/AI computing resources
  - CDN for static asset delivery

### Internal Dependencies
- **Data Engineering Team**: ETL pipeline development and maintenance
- **ML Engineering Team**: Model development, training, and deployment
- **Frontend Development**: Interactive map and user interface
- **Backend Development**: API development and database management
- **DevOps**: Infrastructure setup and monitoring

### Timeline Dependencies
- Government data access approval: 2-4 weeks
- Initial data collection and cleaning: 4-6 weeks
- ML model development: 8-12 weeks
- Frontend development: 6-8 weeks (parallel with ML work)
- Testing and integration: 4 weeks
- **Estimated MVP Timeline**: 5-6 months

## Technical Architecture Overview

### Data Pipeline
1. **Data Ingestion**: Automated monthly sync from government APIs
2. **Data Processing**: ETL pipeline for cleaning and standardization
3. **Feature Engineering**: Transform raw data for ML model consumption
4. **Model Training**: Automated retraining with updated datasets
5. **Prediction Service**: Real-time API for rent estimates

### System Components
- **Frontend**: React-based web application with mapping libraries
- **Backend**: Python/Node.js API server with PostgreSQL database
- **ML Service**: Python-based prediction service (scikit-learn/TensorFlow)
- **Data Store**: Time-series database for historical trend analysis
- **Cache Layer**: Redis for frequently accessed predictions and map data

This PRD establishes the foundation for creating Taiwan's most comprehensive rental information platform, serving the public interest through transparent, data-driven housing insights.