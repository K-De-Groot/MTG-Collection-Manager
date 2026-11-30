# MTG Collection Manager
A database-driven desktop application for managing and organising
Magic: The Gathering card collections.

The application is being developed using **Python**, **CustomTkinter**, 
**MySQL**, and the **Scryfall API**.

**Development status:** Actively in development – core backend 
functionality implemented, GUI integration in progress.

## Contents
- [Project Overview](#project-overview)
- [Application Screenshots](#application-screenshots)
- [Technologies](#technologies)
- [Features](#features)
- [Application Architecture](#application-architecture)
- [Database Design](#database-design)
- [Technical Design Decisions](#technical-design-decisions)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Testing](#testing)
- [Development Progress](#development-progress)

## Project Overview
The MTG Collection Manager is an independent software development
project designed to help collectors organise, track and manage
their physical Magic: The Gathering card collections.

The application integrates with the Scryfall API to retrieve
card information and uses a relational MySQL database to store
card metadata, collection inventory, storage locations and
transaction history.

## Application Screenshots
The following screenshots show the current GUI prototype.
Backend integration is in progress.

### Collection
![Collection Interface](docs/screenshots/collection.png)

### Single Card Entry
![Single Add Interface](docs/screenshots/single-add.png)

### Bulk Card Entry
![Bulk Add Interface](docs/screenshots/bulk-add.png)

## Project Motivation
I started this project to develop a practical solution for
organising my own card collection while applying the knowledge
gained through my Backend Programming studies at Goxstad Akademiet.

As my programming knowledge has developed, I have revisited
and refactored the original application to improve its database
design, application architecture, maintainability and separation
of responsibilities.

The project combines my interest in programming, problem-solving,
data organisation and Magic: The Gathering.

## Technologies

| Technology    | Purpose                                    |
|---------------|--------------------------------------------|
| Python 3.13   | Application logic and backend development  |
| MySQL 8.0.33  | Relational database and data persistence   |
| CustomTkinter | Desktop graphical user interface           |
| Tkinter / ttk | Tables and additional GUI components       |
| Scryfall API  | External card information                  |
| Requests      | HTTP requests and API communication        |
| JSON          | External API response processing           |
| python-dotenv | Environment configuration                  |
| Git / GitHub  | Version control                            |

## Features
### Backend Functionality
#### Card Management 
- Retrieve cards by name using the Scryfall API.
- Search for different printings of a card.
- Retrieve specific printings using their Scryfall identifiers.
- Process external card data into application-specific structures.
- Store card metadata, sets, colours, types and subtypes.
- Prevent duplicate card printing records.

#### Collection Management
- Add cards to a collection.
- Retrieve and manage collection entries.
- Update card quantities and ownership information.
- Organise cards by storage location, condition and foil status.
- Move cards between storage locations.
- Soft delete collection entries.

#### Collection History and Transactions
- Record collection events and associated transactions.
- Track additions, removals, edits and quantity changes.
- Record movements between storage locations.
- Support card trading workflows.
- Associate transaction prices with currency codes.
- Use database transactions to maintain consistency across
  related operations.

#### Location Management
- Create, retrieve and update storage locations.
- Associate collection entries with physical storage locations.

### Graphical User Interface
The desktop interface is currently under development using
CustomTkinter and Tkinter's ttk components.

The application uses modular GUI components, separated from
the main application entry point.

#### Collection Tab
The interface layout includes:

- Collection summary dashboard.
- Search and filtering controls.
- Scrollable collection table.
- Selected card details panel.
- Card image placeholder.
- Controls for quantity changes, editing, moving and removing cards.

#### Add Cards Tab
The interface layout includes:

- Single card and bulk card entry modes.
- Interactive switching between entry modes.
- Card search controls.
- Card printing results table.
- Selected printing details panel.
- Collection entry form.

#### Additional Tabs
The application also contains tabs reserved for:

- Trade management
- Collection history
- Location management
- Collection statistics

The GUI layouts are implemented for the Collection and Add Cards
tabs. Integration with the backend is currently in progress.

## Application Architecture
The application follows a layered architecture that separates
the user interface, business logic, database operations and
external API communication.

| Layer        | Responsibility                             |
|--------------|--------------------------------------------|
| GUI          | User interface and interaction             |
| Services     | Application workflows and business logic   |
| Repositories | Database queries and data access           |
| Database     | Database connections and relational schema |
| External API | Card data retrieval and transformation     |

This separation is intended to improve maintainability,
testability and extensibility.

The following diagram represents the intended application
architecture. GUI integration is currently under development.

```mermaid
flowchart TD
    GUI["GUI - CustomTkinter / ttk"]
    Services["Service Layer"]
    CardDatabase["Card Data Coordination"]
    Repositories["Repository Layer"]
    API["Scryfall API Module"]
    Database[("MySQL Database")]
    Scryfall["External Scryfall API"]

    GUI -.-> Services
    Services --> CardDatabase
    Services --> Repositories
    Services --> API
    CardDatabase --> Repositories
    Repositories --> Database
    API --> Scryfall
```

## Database Design
The relational MySQL database consists of 13 tables covering
card metadata, collection management, storage locations and
transaction history.

### Key Database Features
- Primary and foreign key constraints.
- One-to-many and many-to-many relationships.
- Junction tables with composite primary keys.
- Unique constraints to prevent duplicate records.
- CHECK constraints to enforce data integrity.
- ENUM data types for controlled values.
- Soft deletion of collection entries.
- Automatically maintained creation and modification timestamps.
- Reference data for card colours.
- Transaction prices and currency information.

### Database Relationships
```mermaid
erDiagram
    MTG_Set ||--o{ Card : contains
    Card ||--o{ Collection : stored_as
    Location ||--o{ Collection : contains

    Card ||--o{ Card_Colour_Map : has
    Colour ||--o{ Card_Colour_Map : references

    Card ||--o{ Card_Type_Map : has
    Type ||--o{ Card_Type_Map : references

    Card ||--o{ Card_Subtype_Map : has
    Subtype ||--o{ Card_Subtype_Map : references

    Collection_Event ||--o{ Collection_Transaction : contains
    Collection_Transaction ||--o{ Collection_Transaction_Item : contains
    Card ||--o{ Collection_Transaction_Item : references

    Location |o--o{ Collection_Transaction_Item : source
    Location |o--o{ Collection_Transaction_Item : destination
```

### Business Rules
Business rules are enforced through database constraints
and application logic.

Examples include:

- Collection and transaction quantities must be greater than zero.
- Market prices and transaction prices cannot be negative.
- Card printings must be unique.
- Collection entries are unique based on card printing,
  location, foil status and condition.
- Incoming transaction items require a destination location.
- Outgoing transaction items require a source location.
- Internal moves require two different locations.
- Transaction prices and currencies must be provided together.

## Technical Design Decisions
### Separation of Card and Collection Data
Card metadata is stored independently of owned collection entries.

This allows a single card printing to be referenced by multiple
collection entries with different locations, conditions and
foil statuses without duplicating card metadata.

### Soft Deletion
Collection entries can be marked as deleted rather than being
permanently removed from the database.

This supports historical record preservation and the
management of previously owned collection entries.

### Transaction Management
Collection changes and their associated history records
are coordinated through a transaction service.

Database transactions are used to ensure that related
operations succeed or fail together, reducing the risk
of partially completed collection changes.

### External API Integration
Communication with the Scryfall API is handled by a
dedicated API module.

External JSON responses are transformed into structured
Python dictionaries before being used by other parts
of the application.

### Configuration and Security
Database connection credentials are stored in environment
variables rather than being hardcoded into the source code.

Local environment files and virtual environments are
excluded from version control.

An example configuration file is provided for local setup.

## Project Structure
```text
MTG-Collection-Manager/
├── api/
│   ├── __init__.py
│   └── scryfall_api.py
├── docs/
│   └── screenshots/
│       ├── collection.png
│       ├── single-add.png
│       └── bulk-add.png
├── gui/
│   ├── __init__.py
│   ├── add_cards_tab.py
│   └── collection_tab.py
├── repositories/
│   ├── __init__.py
│   ├── card_repository.py
│   ├── collection_repository.py
│   ├── colour_repository.py
│   ├── event_repository.py
│   ├── location_repository.py
│   ├── set_repository.py
│   ├── subtype_repository.py
│   ├── transaction_repository.py
│   └── type_repository.py
├── services/
│   ├── __init__.py
│   ├── card_service.py
│   └── transaction_service.py
├── tests/
│   ├── __init__.py
│   └── database_test.py
├── .env.example
├── .gitignore
├── app.py
├── card_database.py
├── database.py
├── Database.sql
├── README.md
└── requirements.txt
```

### Package Responsibilities

| Package / File     | Responsibility                                       |
|--------------------|------------------------------------------------------|
| `api/`             | External API communication and data processing       |
| `gui/`             | Modular graphical user interface components          |
| `repositories/`    | Database queries and data access                     |
| `services/`        | Business logic, workflows and transaction management |
| `tests/`           | Manual development testing                           |
| `app.py`           | Application entry point and GUI configuration        |
| `card_database.py` | Coordination of card data persistence                |
| `database.py`      | MySQL connection management                          |
| `Database.sql`     | Database schema, constraints and reference data      |
| `docs/`            | Project documentation and application screenshots    |

## Installation and Setup
### Prerequisites
- Python 3.13 (developed using Python 3.13.5)
- MySQL Server 8.0.33
- MySQL Workbench or another MySQL client
- Git
- Tkinter support
- Internet connection for Scryfall API functionality

### 1. Clone the Repository
```bash
git clone https://github.com/K-De-Groot/MTG-Collection-Manager.git
cd MTG-Collection-Manager
```

### 2. Create a Virtual Environment
```bash
python -m venv .venv
```

Activate the virtual environment.

Windows PowerShell:
```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:
```bash
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
python -m pip install -r requirements.txt
```

### 4. Set Up the Database
Ensure that MySQL Server is installed and running.

Execute `Database.sql` using MySQL Workbench or another
MySQL client with appropriate database permissions.

The script creates the database, tables, relationships,
constraints and initial colour reference data.

### 5. Configure Environment Variables
Create a local `.env` file using `.env.example` as a template.

```env
DB_HOST=localhost
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=MTG_Collection_Updated
```

Replace the placeholder values with your local database
connection details.

Do not commit the `.env` file to version control.

### 6. Run the Application
```bash
python app.py
```

The current version launches the desktop interface.
Not all backend functionality is accessible through the
GUI at this stage of development.

## Testing
Manual development testing is used to evaluate database
operations and backend workflows.

### Transaction Rollback Testing
The development script in `tests/database_test.py`
contains a scenario designed to simulate a failed
card trade involving an invalid incoming card ID.

The expected behaviour is that related database operations
are rolled back, preventing partially completed trades.

The script requires existing test data and should only
be run against a dedicated development or test database.

It is a manual development test rather than an automated
test with assertions.

Expanded automated testing is planned for future development.

## Development Progress
### Backend
- [x] Relational database schema
- [x] Database connection management
- [x] Repository layer
- [x] Card management workflows
- [x] Collection management workflows
- [x] Scryfall API integration
- [x] Location management
- [x] Collection history and transactions
- [x] Trade workflow

### Graphical User Interface
- [x] Main application window
- [x] Tab navigation
- [x] Modular GUI structure
- [x] Collection tab layout
- [x] Add Cards tab layout
- [x] Single and bulk entry mode switching
- [ ] Database integration
- [ ] Interactive collection search and filtering
- [ ] API integration with GUI
- [ ] Functional collection management controls
- [ ] Bulk card processing
- [ ] Trade interface
- [ ] History interface
- [ ] Location management interface
- [ ] Statistics interface

## Future Development
- Complete GUI and backend integration.
- Implement interactive collection search and filtering.
- Display card images and printing information.
- Implement bulk card entry.
- Complete the remaining application tabs.
- Improve API error handling and pagination.
- Introduce automated unit and integration testing.
- Improve application logging and user feedback.

## External Resources
- [Scryfall API Documentation](https://scryfall.com/docs/api)
- [CustomTkinter Documentation](https://customtkinter.tomschimansky.com/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Requests Documentation](https://requests.readthedocs.io/)

This is an independent personal project and is not affiliated
with Wizards of the Coast or Scryfall.

## Author
**Kalisha De Groot**

Backend Programming Student at Goxstad Akademiet (2025–2027).

- [GitHub](https://github.com/K-De-Groot)
- [LinkedIn](https://www.linkedin.com/in/kalisha-de-groot-a450861a9/)