Raw steps to implement a new service:

* Read [draft guidelines on implementing a new service](http://www.audiocommons.org/assets/files/AC-WP2-UPF-D2.6%20Service%20Integration%20Draft%20Guidelines.pdf)
* Install Docker
* Checkout Audio Commons Mediator repository (this repository)
* Write your Python code and save it in `/services/3rd_party/FILENAME.py`
* Add an entry for your service in `/services/services_conf.cfg` with the necessary keys and parameters to have the service running
* Add an entry for your service in `/services/test_services.cfg` with the necessary parameters for testing your service (query terms, etc.)
* Run the test command like: `docker-compose run --rm web python manage.py test_service SERVICE_NAME`
