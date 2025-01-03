[Home](Home) / [Data Architecture](Data-Architecture)

This page presents and compare several data architecture options to syncronise, normalise, denormalise and integrate bespoke data sources with the **Open Timetable Cloud** application when the [Open Timetable Standard](https://github.com/bonafide-ngo/opentimetable-standard) is not a source option. The data process can work in 2 ways, as a `GET` where the application fetches the source data, or `PUT` where the source data is pushed to the application:

- The `Option 1. PUT - CSV Upload` is recommended only for Sponsors with few and limited infrastructure resources, like working on files (ie. Excel / CSV) rather than availing of databases. 
- The `Option 2. PUT - ETL` and `Option 4. GET - Sync` are the preferable implementations as they offer the best balance of security, autonomy, resilience, scalability, perfomance and maintenance when either an ETL solution is available or a SaaS / Cloud solution is preferable. See the `Effort Matrix` and `Responsability Matrix` for both options.
- The `Option 3. GET - Live Feed` is the most discouraged due to its limitations.

**Steward obs.** + **Sponsor obs.**
- Both agree on `Option 4. GET - Sync` to be ideal for a SaaS solution.

## Matrices

### Effort
| Stakeholder | Option 2 | Option 4 | Example |
| --- | --- | --- | --- |
| Sponsor's IT Infrastructure | _Low_ | _Low_ | Providing VPN or firewall config |
| Sponsor's IT Management | **Medium** | _Low_ | Manage the parties |
| Sponsor's ETL Vendor | **Medium** | n/a | Create and support the ETL |
| Sponsor's Timetable Staff | _Low_ | _Low_ | Manage the App's Admin Panel |
| Stewardhip | **Medium** | `High` | Implement, run and support the SaaS solution | 

### Responsability

| Stakeholder | Option 2 | Option 4 | Example |
| --- | --- | --- | --- |
| Sponsor's IT Infrastructure | _Low_ | _Low_ | Maintain a good VPN or firewall service |
| Sponsor's IT Management | **Medium** | _Low_ | Project success |
| Sponsor's ETL Vendor | `High` | n/a | Ensure a good ETL service + RTO / RPO |
| Sponsor's Timetable Staff | _Low_ | _Low_ | Trigger the Suspend / Rollback |
| Stewardhip | **Medium** | `High` | Ensure a good SLA for the SaaS solution | 

## Option 1. PUT - CSV Upload

The Timetable Staff will need to generate autonomously the required data in CSV format and upload it through the Open Timetable Cloud - Admin Panel. The data required could be generated through reports created by the Sponsor. Upon upload, an automated process will commence to ingest and transform the data and make it available for the application.

### Pros
- The refresh rate is determined by the Timetable Staff
- High resiliency as the data will be accessed away from the transactional system
- High performance and scalability as the data resides within the SaaS / Cloud solution

### Cons
- Dependent on Sponsor
- Dependent on CSV report creation by the Sponsor
- Dependent on Timetable Staff to upload the CSV
- High risk for data validation / sanitisation because of the CSV text-format

![put1](https://github.com/bonafide-ngo/timetable-viewer/assets/134528581/6d0f6d3c-fb14-43cc-87cd-b2f1968f2d01)

## Option 2. PUT - ETL (Extract Transform and Load)

The Timetable Staff's Sponsor will create an ETL job to load the required data to the remote application staging database. This will be a scheduled job. Upon completion of insertion of data an automated process will commence to ingest and transform the data and make it available for the application

### Pros
- Automated scheduled job with a rate determined by the Sponsor
- Stable data-write between the data sources and the application staging database
- The Timetable Staff can access some extra features:
  * Rollback the timetable data to a specific point in time (aka `time-machine`)
  * Suspend option to freeze timetable data
- High resiliency as the data will be accessed away from the transactional system
- High performance and scalability as the data resides within the SaaS / Cloud solution
- Medium flexibility as most operations are delegated to the SaaS solution
- Ensuring a good level of SLA for the SaaS solution

### Cons
- Reliance on the Sponsor to build maintain and support ETL process
- Rigid in ETL scheduling 
- On-demand sync option no directly availabe but mitigated by an efficient/frequent scheduling
- SaaS solution dependent on the ETL
- Privacy / GDPR implications related to the ETL managed by the Sponsor
- RTO and RPO for the ETL dependency do not apply to the SaaS solution 

![put2](https://github.com/bonafide-ngo/timetable-viewer/assets/134528581/042f85ab-d4aa-4331-b203-3a4137d9d8bf)

## Option 3. GET - Live Feed

A secure VPN connection is created between the Sponsor and the Open Timetable Cloud infrastructure. The required data is available through a series of views that are consumed by the application as a Live Feed. All users' data requests must pass trough the VPN.

### Pros
- No data ingestion
- Real-time data feed

### Cons
- Poor performance, due to the eventual tunnelling and dependency on a remote live feed
- Limited scalability due to the infrastructure dependency 
- Low resiliency as the data will be accessed from a transactional system
- No data normalisation (bespoke architecture)
- No data rollback
- No data freeze
- RTO, RPO are not applicable to a SaaS solution
- Poor SaaS' SLA
- Sponsor must provide a VPN connection to users' real-time traffic

![get1](https://github.com/bonafide-ngo/timetable-viewer/assets/134528581/e33cdf09-661c-42a9-ba12-5b5a2a34fbd3)

## Option 4. GET - Sync

A secure VPN connection is created between the Sponsor and the Open Timetable Cloud infrastructure.
The application will be configured to have both a scheduled ingest of data and the option for on-demand synch of data through the Timetable Viewr - Admin Panel. The data will be consumed into a staging database and an automated process will commence to ingest and transform the data and make it available for the application.

### Pros
- Automated scheduled job with a configurable rate
- The Timetable Staff can access extra features:
  * Trigger on-demand syncs during heavy periods of updates
  * Rollback the timetable data to a specific point in time (aka `time-machine`)
  * Suspend option to freeze timetable data
- High resiliency as the data will be accessed away from the transactional system
- High performance and scalability as the data resides within the SaaS / Cloud solution
- High flexibility as the operation is delegated to the SaaS solution
- Providing the closest solution to a `plug & play` scenario, making it most suitable to a SaaS model.
- Insulation of the data-source, decoupling source database from SaaS
- Read-only access via vetted DB-views 
- No privacy / GDPR implications due to fully-anonymised data ingestion / processing
- Ensuring a good level of RTO, RPO, SLA for the SaaS solution

### Cons
- Sponsor must provide a VPN connection to the data-source for read-only syncing operations only.

![get2](https://github.com/bonafide-ngo/timetable-viewer/assets/134528581/478d5b4a-267f-47b2-8f54-9cc9e6fc1ee4)
