## Users

* `POST /api/users(.:format) api/users#create` - creates a new user

## Sessions

* `DELETE /api/session(.:format) api/sessions#destroy` - logout
* `POST /api/session(.:format) api/sessions#create` - login 
* `GET /api/session/:email(.:format) api/sessions#show` - check if email exists

