# AI Lead Journey

## Goal
Building toward an AI Lead role — going from zero AI background to hands-on
credibility with generative AI, agentic systems, and AI governance.

## Background
19 years in IT Industry, moving toward AI leadership as industry increasingly needs people 
who can bridge domain expertise with AI implementation, not just engineers building 
models in isolation.

## Plan
90-day roadmap: AWS AI Practitioner cert → GenAI fundamentals → RoadSense
(flagship project) → multi-agent extension → AWS Generative AI Developer -
Professional cert

## Progress Log

### Week 1
- Day 1 (July 22 ): Set up environment, started Andrew Ng's GenAI
  course, posted publicly on LinkedIn about starting this journey.

## Projects

### RoadSense — a route safety agent (in progress)

**The problem**: I was driving Dallas → Chicago and got caught in an unwarned
snowstorm near Bloomington. Google Maps told me about road closures — not
the storm building along my route while I was already driving.

**Why existing apps don't solve this**: Drive Weather and Wayther already
do route-based weather forecasting, and they're good at it. But they're
built for pre-trip planning — none of them keep watching once you've
already left, which is exactly when I needed the warning.

**What this agent does differently**:
- Outputs a decision with reasoning (delay, reroute, or stop), not just a
  radar overlay you have to interpret yourself
- Monitors conditions continuously after departure and proactively alerts
  if things change mid-trip
- Personalizes recommendations to vehicle type and risk tolerance

**Stack**: LangGraph/CrewAI agent, api.weather.gov (NWS forecasts + winter
storm alerts), TomTom/Google routing API, Streamlit demo

**Status**: Week 5-8 of the roadmap. Not started yet.

## Certifications
- [ ] AWS Certified AI Practitioner
- [ ] AWS Certified Generative AI Developer - Professional
