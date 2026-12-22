<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Relkita: train ticket booking app with seat picker

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Relkita is a Flutter interface for buying train tickets. The traveller picks the route and dates on a dashboard, compares train classes, chooses a seat on a carriage map and reviews the booking before paying.

**Product form:** a mobile app for Android and iOS. It is a UI study, not a ticketing service.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |   |
|---|---|---|
| <img src="https://i.postimg.cc/bNVs9vMX/Screenshot-2023-07-10-at-20-19-23.png" alt="Relkita 1" width="200" /> | <img src="https://i.postimg.cc/W1QzxHTX/Screenshot-2023-07-10-at-20-19-26.png" alt="Relkita 2" width="200" /> | <img src="https://i.postimg.cc/Bn8tY09j/Screenshot-2023-07-10-at-20-21-06.png" alt="Relkita 3" width="200" /> |

## Background

Ticket apps pack a lot into small screens: a route form, a date range, class options and a seat map that must stay readable on a phone. This project practises those layouts in Flutter, with a bottom navigation shell and custom widgets for the seat grid.

## Features

**Booking**
- Dashboard with From and To stations, depart and return dates.
- Train classes to compare before choosing.
- Seat picker on a carriage layout.
- Booking detail with the trip summary.

**Navigation**
- Bottom navigation for Dashboard, Order, Favorite and User.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Interface | Google Fonts, intl |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/relkita.git
cd relkita
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
