# Kitchensink

Kitchen Sink is a developer companion application, showcasing the use of nearly every aspect available in Panax ready for consumption:

- API calls
- Control Types
    - Views:
      - Grids
      - Forms
      - Cards
      - Nested Views
      - Master-Detail
      - Template
    - Controls: ...

# Deployment Recipe (docker-like)

## 1. SQL Server (PanaxDB)

### 1.1. Clone directory structure

    $ cd C:\
    $ git clone https://github.com/panaxit/kitchensink-datamodel.git

### 1.2. Restore Backup in SSMS (PanaxDB + Kitchensink)

Latest: [Kitchensink-0.0.1.zip](https://github.com/panaxit/kitchensink-datamodel/blob/master/Backup/Kitchensink-0.0.1.zip)

> Restore files inside the `App_Data` directory, example:
> - `C:\kitchensink-datamodel\App_Data\data.mdf`
> - `C:\kitchensink-datamodel\App_Data\data_log.ldf`

## 2. Backend

### 2.1. PanaxJS Driver (Optional)

Clone & Run: [PanaxJS Driver Instructions](https://github.com/panaxit/panax/wiki/PanaxJS-Driver)

#### NPM Link locally

    $ npm link

### 2.2. PanaxUI API

Clone & Run: [PanaxUI API Instructions](https://github.com/panaxit/panax/wiki/PanaxUI-API-Node.js)

#### NPM Link PanaxJS dependency [Optional](https://github.com/panaxit/panax/wiki/Kitchen-Sink#21-panaxjs-driver-optional)

    $ npm link panaxjs

## 3. Assets

Unpack [templates](https://github.com/panaxit/kitchensink-datamodel/blob/master/Backup/Kitchensink-assets-templates-0.0.1.zip) and [uploads](https://github.com/panaxit/kitchensink-datamodel/blob/master/Backup/Kitchensink-assets-uploads-0.0.1.zip) assets to `panaxui-nodejs/templates` and `panaxui-nodejs/public/uploads` respectively

## 4. Frontend

### 4.1. PanaxUI GUI AngularJS

Clone & Run: [PanaxUI GUI AngularJS Instructions](https://github.com/panaxit/panax/wiki/PanaxUI-GUI-AngularJS)