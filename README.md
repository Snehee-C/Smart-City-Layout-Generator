# Smart City Layout Generator

An algorithm that lays out a smart city on a grid. You give it the size of the area and it places 10+ zone types (residential, commercial, industries of three sizes, hospitals and clinics, educational, airport, parks, dense green and water bodies), following the rules and constraints you would normally worry about in city planning, like keeping certain zones apart or close.

This is the project behind our paper **"Application of Machine Learning and Artificial Intelligence for Automatic Layout Generation for Smart Cities"** (IEEE, 2024), which placed **2nd at the L&T hackathon**.

## How it works

- You enter the area and the percentage of land for each zone type
- The notebook builds a zone grid and places each zone while checking coordinates are valid and distances between zones respect the constraints
- The result is drawn as a colour-coded city map with matplotlib

## Files

- `Smart City Layout Generator.ipynb` has the full algorithm
- `smart city layout generator.pptx` is the presentation from the hackathon

## Running

Open the notebook and run the cells. It uses only `numpy` and `matplotlib`.
