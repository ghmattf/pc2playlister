# pc2playlister

A WordPress plugin (plugin name: *Badlands Playlists*) that builds **unofficial, fan-made per-show playlist feeds** (Podcasting 2.0, `podcast:medium` = `podcastL`) from the Badlands Media RSS feed, keeps them up to date on a schedule, notifies [Podcast Index](https://podcastindex.org) when a playlist changes, and also pings [podping.cloud](https://github.com/Podcastindex-org/podping.cloud) if you have a token.

The playlists contain only `podcast:remoteItem` references (the original feed's GUID plus each episode's GUID) and a link to the latest episode's artwork. No audio, show notes or artwork is copied or stored: apps look the episodes up from the original publisher's feed.

## How it works

1. A daily WP-Cron job downloads `https://feed.podbean.com/badlandsmedia/feed.xml` (using `ETag` / `If-Modified-Since`).
2. Each episode is assigned to a show from its title prefix (`Show Name: ...`, `Show Name Ep. 12: ...`, `Show Name (S3E7): ...`, `Show Name [1.23]: ...`).
3. One static file per show is written to `wp-content/uploads/playlists/badlands/<show>.xml`.
4. A playlist is rewritten, and announced, only when its content actually changed. Announcing means:
   - **Podcast Index** is notified through its `hub/pubnotify` endpoint (`GET https://api.podcastindex.org/api/1.0/hub/pubnotify?url=<playlist feed>`). This needs no API key and no setup, and asks Podcast Index to re-check the feed soon.
   - **podping.cloud** is pinged too, if `BADLANDS_PLAYLISTS_PODPING_TOKEN` is set.

   Each notification is queued per playlist and retried on later runs if it fails (up to 5 attempts).

Safeguards: truncated or suspiciously small downloads are refused and existing playlists are left untouched; files are written atomically; overlapping runs are locked out.

## Install

1. Zip the `badlands-playlists` folder (or use a release zip) and upload it via **Plugins → Add New → Upload Plugin**, then activate.
2. Playlists appear at `https://<your-site>/wp-content/uploads/playlists/badlands/<show>.xml`.
3. **Settings → Badlands Playlists** has two tabs: **Status** (default: next run, last run, the show list, unsorted episodes and a "Run now" button) and **Settings** (all options below). There is also a "Settings" link on the Plugins screen.

The feed URLs default to `phafe.com`. Set `BADLANDS_PLAYLISTS_BASE_URL` and `BADLANDS_PLAYLISTS_LINK` (below) for your own site. Each playlist's `podcast:guid` is derived from its URL, so don't change the URL once feeds are submitted anywhere (the Settings tab warns you if you do).

## Configuration

Everything except the podping token can be set on the **Settings** tab: contact address, schedule, minimum episodes, excluded shows, show name aliases (one `Variant => Canonical` per line), Podcast Index notification, and (under Advanced) the playlist folder URL and site link. Changes are used at the next run; press *Run now* to apply them immediately.

### `wp-config.php` constants

A constant always overrides the Settings tab. A field locked by a constant is shown disabled with a note. The podping token can only be set here: it is a secret and is never stored in the database.

| Constant | Purpose |
| --- | --- |
| `BADLANDS_PLAYLISTS_PI_NOTIFY` | Notify Podcast Index when a playlist changes. On by default; set to `false` to turn it off. |
| `BADLANDS_PLAYLISTS_PODPING_TOKEN` | podping.cloud token. Keep it here, not in the database. Without it, playlists still build, Podcast Index is still notified, and podpings wait in a queue. |
| `BADLANDS_PLAYLISTS_CONTACT` | Address shown in each description for removal requests. |
| `BADLANDS_PLAYLISTS_SCHEDULE` | `hourly`, `twicedaily` or `daily` (default). |
| `BADLANDS_PLAYLISTS_MIN_EPISODES` | Episodes a show needs before it gets a playlist (default 3). |
| `BADLANDS_PLAYLISTS_EXCLUDE` | Array of show slugs to skip, e.g. `array( 'badlands-media-special-coverage' )`. |
| `BADLANDS_PLAYLISTS_BASE_URL` | Public URL of the playlist folder. |
| `BADLANDS_PLAYLISTS_LINK` | Site URL used as the channel link. |

Aliases can also be added in code with the `badlands_playlists_aliases` filter (merged with those on the Settings tab):

```php
add_filter( 'badlands_playlists_aliases', function () {
    return array( 'Daily Herold' => 'The Daily Herold' ); // variant => canonical name
} );
```

For a reliable schedule on a low-traffic site, add `define( 'DISABLE_WP_CRON', true );` and have the host's cron call `wp-cron.php` every 5-15 minutes.

## Known limits

- The Badlands feed itself appears to hold only the newest ~1,000 episodes, so older episodes can't be listed from it.
- The Podcast Index notification only works for feeds Podcast Index already knows about. Its answer is the same for an unknown URL, so a success message doesn't prove the feed is indexed. Submit each playlist feed once at [podcastindex.org/add](https://podcastindex.org/add).
- Podcast Index can't delete feeds, and a notification for an unknown URL may add it. Keep the playlist URLs stable and don't point the plugin at a test address.
- The notification reaches Podcast Index only. Apps that listen for podpings need a podping.cloud token, which Podcast Index issues on request; there is no self-serve sign-up.
- This is an unofficial project, not affiliated with or endorsed by Badlands Media. All episodes and artwork remain the property of their owners.

## License

GPL-2.0-or-later (see the plugin header).
