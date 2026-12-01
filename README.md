# Precision Farming for Sustainable Agriculture

## About the Project
A precision farming system designed to provide the appropriate amount of water and nutrients to plants according to their five growth stages. Since the water and nutritional requirements of crops change throughout their growth cycle, the system focuses on stage-specific irrigation and fertigation management.

The proposed system combines soil moisture monitoring, crop-stage-based nutrient management and environmental sensing to support efficient water and fertilizer utilization.

## Problem Statement

Plants require different amounts of water and nutrients at different stages of growth. Traditional irrigation and fertilizer application methods often follow fixed schedules or manual practices, which may lead to overuse or insufficient application of water and nutrients.

The aim of this project is to develop a smart farming approach that manages water and nutrient delivery according to the specific requirements of each crop growth stage.

## Objectives

- Provide water according to the requirements of each crop growth stage.
- Manage nutrient application using crop-specific NPK requirements.
- Monitor soil moisture to support irrigation decisions.
- Reduce unnecessary water and fertilizer usage.
- Support both chemical and organic fertigation.
- Monitor environmental conditions for better crop management.

## Five Crop Growth Stages

The system considers the following five stages of plant growth:

1. **Vegetative Stage** – Water and nutrients are managed to support leaf, stem and overall plant growth.
2. **Flowering Stage** – Irrigation and nutrient supply are adjusted to support flower development.
3. **Fruit Setting Stage** – Water and nutrients are managed to support successful fruit formation.
4. **Fruit Development Stage** – Supply is adjusted to support fruit growth and development.
5. **Fruit Maturity Stage** – Irrigation and nutrient management are adjusted according to the crop's maturity requirements.

## Key Features

- Stage-wise irrigation management.
- Crop-specific nutrient management.
- Soil moisture-based irrigation monitoring.
- Automated fertigation concept.
- Chemical fertigation using water-soluble NPK fertilizers.
- Organic fertigation support using Jeevamrut.
- Temperature and humidity monitoring.
- Rain-adaptive irrigation management.
- Pest and disease risk alerts with spray recommendations.
- Mobile-based monitoring and notifications.
- Solar-powered pumping concept.

## Components Used

| Component | Purpose |
|---|---|
| ESP32 | Main controller |
| Soil Moisture Sensors | Monitor soil moisture |
| HDC3022 Sensor | Temperature and humidity monitoring |
| MG996R Servo Motors | Hopper control mechanism |
| Butterfly Valves | Flow control |
| DC Motor | Mixing mechanism |
| Fertilizer Hoppers | Store fertilizer inputs |
| Mixing Tank | Mix fertilizer with water |
| Injector | Fertigation delivery |
| Piping System | Water distribution |

## Working Principle

The system is designed around the five growth stages of a crop. At the beginning of each stage, the crop's water and nutrient requirements are considered for irrigation and fertigation management.

Soil moisture sensors monitor the moisture conditions of the soil. Based on the crop stage and moisture readings, irrigation requirements are determined. Nutrients are supplied through a fertigation arrangement, where water-soluble fertilizers are mixed and delivered to the plants.

Temperature and humidity monitoring provide additional environmental information. The system also considers rainfall conditions to support irrigation management and aims to reduce unnecessary water and fertilizer application.

## Innovation

- Water and nutrient management based on five crop growth stages.
- Crop-specific fertigation management.
- Integration of chemical and organic fertilizer inputs.
- Soil moisture-based irrigation.
- Environmental monitoring for crop management.
- Rain-adaptive irrigation approach.
- Designed for different crops and farming conditions.

## Applications

- Tomato cultivation
- Grapes
- Pomegranate
- Banana
- Chilli
- Greenhouse farming
- Polyhouse farming
- Drip irrigation-based agriculture

## Expected Benefits

- Efficient water utilization.
- Improved nutrient management.
- Reduced wastage of fertilizers.
- Reduced manual effort.
- Support for sustainable farming.
- Better crop management throughout the growth cycle.

## Project Images

Hardware photographs and project images are available in the `images` folder.

## Future Scope

- IoT-based remote monitoring.
- Weather forecast integration.
- AI-based pest and disease prediction.
- Crop-specific automation for additional crops.
- Improved sensor-based nutrient monitoring.

## Project Information

- **Project Name:** Precision Farming for Sustainable Agriculture
- **Domain:** IoT | Embedded Systems | Smart Agriculture | Automation


