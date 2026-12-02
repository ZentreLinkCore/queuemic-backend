# QueueMic — Backend

Laravel API for a multi-client karaoke platform with shared rooms, song queues and synchronized playback.

## Features
- Create and join rooms; manage members, host transfer and room settings.
- Search songs, add/remove/reorder queue items and control playback.
- Room membership and permission middleware, presence heartbeats and app version checks.
- Real-time broadcasting with Reverb or Pusher; YouTube Data API or offline mock catalog.

## Stack
PHP, Laravel 13, Sanctum, Reverb, MySQL (local), optional PostgreSQL configuration, PHPUnit.

## API overview
| Method | Endpoint (under /api/v1) |
| --- | --- |
| POST | /rooms, /rooms/join |
| GET | /songs/search, /rooms/{code}/queue |
| POST | /rooms/{code}/queue |
| GET | /rooms/{code}/playback, /time |
| GET | /broadcasting/config, /app/version |

See [routes/api.php](routes/api.php) for permissions and the full route list.

## Local setup
Use compatible PHP/Composer and MySQL. Create a local database and configure credentials and broadcasting in .env.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve --host=0.0.0.0 --port=8001
```

Run `php artisan reverb:start` separately when using Reverb. Set KARAOKE_PROVIDER_DRIVER=mock for offline catalog fixtures (no playback), or configure YOUTUBE_API_KEY for YouTube search. Never commit credentials.

## Checks
Run `composer test` and `vendor/bin/pint --test` in a configured development environment. Setup has not been independently smoke-tested for this README.

## Related repositories

- [Backend](https://github.com/ZentreLinkCore/queuemic-backend)
- [Web](https://github.com/ZentreLinkCore/queuemic-web)
- [Mobile](https://github.com/ZentreLinkCore/queuemic-mobapp)
