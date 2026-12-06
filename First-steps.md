Open **Settings** and make these settings in this order. Each one needs the one
before it.

![The settings](images/settings.png)

## 1. Metadata sources

**Settings → Metadata sources.** Movies, Discover and the detail pages need TMDB.
Make a free key at themoviedb.org (Settings → API) and paste the API key.

Series use TVmaze by default, which needs no key. Books use Open Library; a Hardcover
token adds series and genres.

![Metadata sources](images/metadata-sources.png)

## 2. Library folders

**Settings → Library folders.** Add one folder for each kind: movies, series, ebooks
and audiobooks. Quartermaster puts each movie, series or author in its own folder
there.

## 3. Download clients

**Settings → Download clients.** Add qBittorrent, Transmission, Deluge, SABnzbd or
NZBGet. Use **Test** before **Save**. When the client sees the files at another
path than Quartermaster, add a path mapping.

![Download clients](images/download-clients.png)

## 4. Indexers

**Settings → Indexers.** Add a Newznab or Torznab address, or choose a site from the
list of site definitions (the same as in Prowlarr). See [Indexers and downloads](Indexers-and-downloads).

## 5. Profiles

**Settings → Profiles.** The quality profiles tell which qualities you want and when an
upgrade stops. The defaults are a good start.

![Profiles](images/profiles.png)

## 6. Move in from the old apps

Do you use Radarr, Sonarr, Prowlarr, Bindery or Seerr? Import everything at once:
see [Move in from the old apps](Move-in-from-the-old-apps).
