# Geo Snap API

![.NET](https://img.shields.io/badge/.NET-8-512bd4?logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-8-512bd4?logo=dotnet&logoColor=white) ![C#](https://img.shields.io/badge/C%23-12-239120?logo=csharp&logoColor=white)

## Overview
A performant Geo-Spatial API built with .NET 8, providing tools for calculating distances, bounding box filtering, and radius-based queries for point-of-interest data.

## Features
- CRUD operations for Geo Points.
- Haversine distance calculation.
- Near-me radius searching.
- In-memory data persistence.

## Tech Stack
- .NET 8 / ASP.NET Core
- C# 12
- Swagger/OpenAPI

## Getting Started
1. Ensure .NET 8 SDK is installed.
2. Run `dotnet run`.
3. Navigate to `http://localhost:5000/swagger`.

## API Reference
| Method | Path | Description |
| :--- | :--- | :--- |
| GET | /api/points | List all points |
| POST | /api/points | Create a point |
| GET | /api/points/{id} | Get detail |
| GET | /api/points/search | Search nearby points |

## Project Structure
- Controllers/
- Models/
- Services/
- Stores/

## Available Scripts
- `dotnet run` - Start the API
- `dotnet test` - Run unit tests

## License
MIT

## Author
Built by [@Edx0n](https://github.com/Edx0n)