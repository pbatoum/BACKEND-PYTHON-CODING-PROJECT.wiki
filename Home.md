Welcome to the BACKEND-PYTHON-CODING-PROJECT wiki!

The Project defines 2 APIs:

The providers : 
* url : /api/providers/ 
  * GET /api/providers/ will retrieve all the providers
  * GET /api/providers/id/ will give detail on one providers
  * DELETE /api/providers/id/ remove a provider
  * PUT /api/providers/id/ update a provider
  * POST /api/providers/ create a provider

  All fields are required on provider and email is unique

The serviceareas : 
* url : /api/serviceareas/
  * GET /api/serviceareas/ will retrieve all the serviceareas
  * GET /api/serviceareas/id/ will give detail on one servicearea
  * DELETE api/serviceareas/id/ remove a servicearea
  * PUT api/serviceareas/id/ update a servicearea
  * POST /api/serviceareas/ create a servicearea
  * GET /api/serviceareas/lng/lat/ will get all serviceareas containing the point defined by lat,lng

All are json format

TODO : 
* Add filtering options for the APIs
* Wanted to go MongoDB but lack of Django ORM support for GeoJson field for Mongo
* Add some caching, especially on the getAreas method 
