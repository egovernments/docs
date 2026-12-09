# MDMS Configurations and s3 assets

The Geo Json assets files need to be loaded to s3 bucket and the reference urls need to be mapped in map-config.GeoJsonMapping mdms schema data.

| Master            | Module           | Reference Link                                                                                                                                                                                                           |
| ----------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| map-config        | GeoJsonMapping   | [https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/map-config/geo-json-mapping](https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/map-config/geo-json-mapping)                 |
| dss-dashboard     | dashboard-config | [https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/dss-dashboard/dashboard-config.json](https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/dss-dashboard/dashboard-config.json) |
| HCM-PROJECT-TYPES | projectTypes     | [https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/health/project-types.json](https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/health/project-types.json)                     |
| HCM               | dashboardConfig  | [https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/health/hcm\_dashboard\_config.json](https://github.com/egovernments/egov-mdms-data/blob/UNIFIED-QA/data/mz/health/hcm_dashboard_config.json)     |

To configure dashboard links, add the dashboard URLs to the project type in MDMS

