[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=coverage)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_Net-Project-Package-Extractor&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_Net-Project-Package-Extractor)

# Net-Project-Package-Extractor

The **Net-Project-Package-Extractor** is a commandline application that creates `Software Reuse File` reports in the form of a spreadsheet. This is done by:
  - Reading the contents of .csproj files and extracting ``Package Reference`` information
  - Processing the local nuget cache to complete the Package Reference information
  - generating the report

# Installation

The **Net-Project-Package-Extractor** can be installed as a dotnet tool from https://nuget.org. 

> dotnet tool install --global nppe

have a look at the [[Quick Start|Quick-start]] for more information on how to use it.