# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ...

run the below code on your terminal 

docker compose pull

docker compose up -d

docker compose exec web bundle exec rails db:migrate
docker compose exec web bundle exec rails db:migrate:cache
docker compose exec web bundle exec rails db:migrate:queue
docker compose exec web bundle exec rails db:migrate:cable
