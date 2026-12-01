# Steam Smart Shopper

My app helps gamers on a budget decide which Steam games to buy by comparing prices, discounts, ratings, and popularity.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
Gamers on a budget have to compare many Steam games to decide which ones are worth buying. Steam Smart Shopper makes this decision easier by organizing useful game information in one application.

## What it does
My app answers three questions:
1:**Fit:** Which highly rated games fit the user's preferred genre and budget?
2:**Deals:** Which Steam games are currently on sale within the user's budget, and how close are they to their lowest recorded price?
3:**Popularity:** Which highly rated games within the user's budget have the highest recorded peak player counts?

## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

The CheapShark API provides current Steam deals and historical lowest prices recorded across supported retailers.

## Built with
- Python and pandas, in Google Colab
- CheapShark API
- Requests Library
- GitHub

## How to run it
1. [Open Steam Smart Shopper in Google Colab](https://colab.research.google.com/github/laurencushing/steam-smart-shopper/blob/main/steam_smart_shopper.ipynb).
2. Sign into Google if prompted.
3. Select Runtime > Run all.
4. The dataset automatically loads from GitHub.
5. Choose an option from the interactive menu.
6. Enter your budget and genre when requested.
7. Select option 4 to exit.

No dataset download, Google Drive access, or API key is required.

## Example output
Welcome to Steam Smart Shopper!
1. Find games by genre and budget
2. Find current Steam deals
3. Find popular games
4. Exit

For example, a user searching for popular games with a $15 budget may receive recommendations including Dota 2, Apex Legends, and Stardew Valley.

## Limitations
Game ratings, dataset prices, and peak player counts come from the original dataset and are not updated in real time. Current deals are retrieved separately through CheapShark. Historical lowest prices may include retailers other than Steam.

## AI Use Disclosure
I used ChatGPT throughout this project to help integrate the CheapShark API, troubleshoot errors, and improve documentation. I created, entered, ran, and tested the code in Google Colab and used the AI explanations to help understand how the code works. 

## Author
Lauren Cushing
University of Georgia
MIST 4600 - Fall 2026
