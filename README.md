# Classics Language Tools API

This is an API for recording and storing ancient texts (poetry, prose, etc.), designed with my favourite Classical texts from Ancient Greece and Rome in mind. Written in ASP.NET, it is the companion project to my [Classics Suite Website](https://github.com/alkandrana/classics-suite-react.git).

## Description

Although this project was created to accompany the corresponding website, which handles much of the complex user account functionality behind the scenes, it can of course be queried as a free-standing API. Install and run the server, and go to [http://localhost:5232/swagger/index.html](http://localhost:5232/swagger/index.html) in your browser to view complete documentation for all endpoints.

## Getting Started
* As the API is not yet hosted, the only way to run it is to clone the repo and run the server locally:

### Dependencies

* dotnet sdk
* ef core, installed via `dotnet tools`
* postgresql server

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/alkandrana/ClassicsLanguageToolsAsp.git
   cd ClassicsLanguageToolsAsp/ClassicsLanguageToolsAsp/
   ```

2. Database setup:
   The API is currently configured to use the postgresql DBMS. The current configuration of the Program.cs file expects a connection string in an appsettings.Development.json file following this format:
   ```
   Host=localhost;Port=5432;Database=<database_name>;Username=<your_username>;Password=<your_password>
   ```
   - Initialize the database:
   ```bash
     dotnet ef database update
   ```
## Usage

Start the server:

```bash
  dotnet run
```

## Authors

Contributors' names and contact info

Rosa Myers  
GitHub Profile: [@alkandrana](https://github.com/alkandrana)
LinkedIn Profile: [@rosaleemyers](https://www.linkedin.com/rosaleemyers)

## Version History

* Not yet released

## License

This project is licensed under the MIT License - see the LICENSE.md file for details
