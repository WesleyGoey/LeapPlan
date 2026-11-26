<div align="center">

# ✈️ LeapPlan

**A travel planner for iPhone, iPad, and Apple Watch: generate day-by-day itineraries from real places, see routes on the map, and ask an AI travel assistant.**

![Swift](https://img.shields.io/badge/swift-F54A2A?style=flat&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat&logo=swift&logoColor=white)
![watchOS](https://img.shields.io/badge/watchOS-000000?style=flat&logo=apple&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-a08021?style=flat&logo=firebase&logoColor=ffcd34)
![Foursquare](https://img.shields.io/badge/Foursquare-Places_API-F94877?style=flat&logo=foursquare&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama_3.3-F55036?style=flat)

</div>

> Mobile Application Development project (Semester 4) at **Universitas Ciputra Surabaya** · Apr – Jun 2026 · Team of 3

## Overview

Planning a holiday usually means juggling maps, notes, and search results. LeapPlan keeps it in one place: pick a destination and dates, choose how many meals and places you want each day, and the app builds an itinerary from real places on Foursquare. Each day shows the route on a map, the order of places can be changed by dragging, and trips sync to an Apple Watch companion app.

## Features

**Trips**

- Trips are grouped into **Upcoming**, **Ongoing**, and **Past** based on their dates
- **Generate a trip**: choose a city, dates, and the number of meals and places per day; the app fills each day with places from the Foursquare Places API
- **Manual trips**: create an empty trip and add places yourself
- **Trip detail**: day-by-day plan with routes drawn by MapKit; drag to reorder places, add or remove places, edit or delete the trip

**Explore**

- Search places live on a map, or tap a point of interest on Apple Maps
- Jump to your current location
- Add any place to a specific day of a trip

**LeapBot (AI assistant)**

- Travel chatbot powered by Groq (Llama 3.3 70B), limited by its system prompt to travel planning topics

**Apple Watch**

- Trip list and trip detail with the route map, synced from the iPhone through WatchConnectivity
- Reorder places from the watch; shows a prompt to log in on the iPhone first

**Account**

- Email and password login with Firebase Auth; profile with photo (stored as Base64 in Firestore)

## Tech Stack

| | |
| --- | --- |
| Language | Swift |
| UI | SwiftUI (iPhone and iPad), watchOS app |
| Maps and location | MapKit, CoreLocation |
| Backend | Firebase Authentication, Cloud Firestore |
| External APIs | Foursquare Places API, Groq API |
| Device sync | WatchConnectivity |
| Architecture | MVVM with services and repositories behind protocols |
| Testing | XCTest: unit tests for repositories, services, and ViewModels with mocks |

## Architecture

```text
LeapPlan/                 # iPhone and iPad app
├── Views/                # Trips, Explore, Chat, and Profile tabs
├── ViewModels/           # Trip, destination, search, chat, profile
├── Services/             # Business logic, location, watch session
├── Repositories/         # Firebase Auth, Firestore, Foursquare, Groq
└── Models/               # Trip, DayPlan, destinations, API responses
Leaplan_Watch Watch App/  # watchOS companion (MVVM, own services and repositories)
LeapPlanTests/            # Unit tests and mocks
```

## Getting Started

Requires a Mac with **Xcode 26** (iOS 26 and watchOS 26 SDKs).

```bash
git clone https://github.com/WesleyGoey/LeapPlan.git
open LeapPlan/LeapPlan.xcodeproj
```

1. Add your API keys in `LeapPlan/Repositories/GroqRepository.swift` ([Groq console](https://console.groq.com/keys)) and `LeapPlan/Repositories/FourSquareRepository.swift` ([Foursquare developer](https://foursquare.com/developers/)).
2. The repository includes the team's `GoogleService-Info.plist`. To use your own Firebase project, replace it and enable **Email/Password** sign-in and **Cloud Firestore**.
3. Choose the **LeapPlan** scheme and an iPhone simulator, then press **Run**. For the watch app, run the **Leaplan_Watch Watch App** scheme on a paired watch simulator.

## Team

| Member | Contributions |
| --- | --- |
| [@WesleyGoey](https://github.com/WesleyGoey) | Foursquare integration, Explore tab and add-to-itinerary, trip and destination ViewModels, Apple Watch trip detail and reordering, Groq chatbot backend, unit test fixes |
| [@Sean-230](https://github.com/Sean-230) | Trips tab (list, generate, manual trip, detail), Apple Watch views, tests |
| [@JesCe303](https://github.com/JesCe303) | LeapBot chat screen, authentication, profile tab, tests |
