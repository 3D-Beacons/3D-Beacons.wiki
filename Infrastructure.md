[[Home]] > **Infrastructure**

# Infrastructure

3D-Beacons consists of a Registry, a Hub and Beacons who host Clients. 
The [3D-Beacons Registry](https://github.com/3D-Beacons/3d-beacons-registry) is used by 
the [3D-Beacons Hub](https://github.com/3D-Beacons/3d-beacons-hub-api) to look up which API 
endpoints are supported by the various [3D-Beacon Clients](https://github.com/3D-Beacons/3d-beacons-client). The Beacons provide data according to 
the 3D-Beacons data specifications ([Current version: 0.3.1](https://app.swaggerhub.com/apis/3dbeacons/3D-Beacons/0.3.1)). 
The Hub collates the data from the Beacons and expose it via Hub API endpoints.

![Image](https://raw.githubusercontent.com/3D-Beacons/3d-beacons-documentation/main/assets/3d-beacons-summary.png)
**Schematical overview of the 3D-Beacons infrastructure**

## 3D-Beacons Registry ([GitHub repository](https://github.com/3D-Beacons/3d-beacons-registry))

The 3D-Beacons Registry records meta-information about all the contributing partner resources and lists the API endpoints that they support. In other words, looking at the registry will give specific information on which API endpoints provide what data from which data resource.

The Registry is implemented as a JSON object that complies with the schema specification, which is also included in this repository.

These are available in `resources` folder in the repository. To add or change a registry entry, make the relevant changes in `resources/registry.json` which should comply with schema defined in `resources/schema.json`.

There is also an installable Python package in this repository which provides utilities like schema validation. Please follow the installation section below for installing the Python package.

## 3D-Beacons Hub API ([GitHub repository](https://github.com/3D-Beacons/3d-beacons-hub-api))

The 3D-Beacons Hub API is an integrator that makes API requests to Beacon APIs and collates, ranks and exposes data. The Hub API is using the 3D-Beacons Registry to look up which Beacons support what API endpoint.

The 3D-Beacons Hub API is currently [available here](https://wwwdev.ebi.ac.uk/pdbe/pdbe-kb/3dbeacons-hub-api/docs#).

## 3D-Beacons Client ([GitHub repository](https://github.com/3D-Beacons/3d-beacons-client))

The 3D-Beacons Client is a stand-alone tool that can parse structural model files as input (.pdb and .mmcif formats), and can expose the data according to the API specifications defined at the [3D-Beacons SwaggerHub](https://app.swaggerhub.com/apis/3dbeacons/3D-Beacons/0.4.0). The 3D-Beacons Hub can then retrieve the exposed data and collate it with the data from all the other data providers. 