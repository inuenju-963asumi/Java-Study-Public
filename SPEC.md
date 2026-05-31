# PROJECT

gis-place-api

# PURPOSE

地点情報を管理するGIS REST APIを作成する。

# TECH STACK

- Java 25
- Spring Boot
- Maven
- PostgreSQL
- PostGIS
- Docker
- GitHub Actions

# API

## POST /api/places

地点登録

## GET /api/places

地点一覧

## GET /api/places/{id}

地点詳細

## GET /api/places/search

距離検索

## GET /api/places/{id}/geojson

GeoJSON出力

# TEST

- JUnit5
- Mockito
- AssertJ
- Testcontainers
- REST Assured
- JaCoCo

# CI

GitHub Actions

# DEFINITION OF DONE

- mvn test成功
- mvn verify成功
- Docker ComposeでPostGIS起動
- GitHub Actions成功
