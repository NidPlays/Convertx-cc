> [!IMPORTANT]
> **This is a fork.** ConvertX-cc is an unofficial fork of [C4illin/ConvertX](https://github.com/C4illin/ConvertX). It is not affiliated with or supported by the upstream project. Please report issues with fork-specific features (OIDC login, etc.) here, not upstream. All credit for ConvertX itself goes to the original author and contributors.

## What's different in this fork

This fork tracks upstream `main` and adds **OpenID Connect (OIDC) single sign-on**:

- **Sign in with your identity provider**: works with PocketID, Keycloak, Authentik, and any other standards-compliant OIDC provider (auto-discovered from `OIDC_ISSUER_URL`).
- **Public and confidential clients**: public clients use Authorization Code + PKCE with no secret; set `OIDC_CLIENT_SECRET` for confidential clients.
- **Automatic user provisioning**: new users are created on their first OIDC login.
- **Account linking**: if a local account already exists with the same email, the OIDC identity is linked to it.
- **OIDC-only mode**: `OIDC_ONLY=true` hides and disables email/password login and registration.
- **Custom login button**: change the label with `OIDC_BUTTON_TEXT` (e.g. "Sign in with PocketID").
- **Database migrations**: the password column is nullable for OIDC-only users, and migrations run in order on startup, so existing databases upgrade in place.
- **Fork image**: published to `ghcr.io/nidplays/convertx-cc` (see [`docker-compose.example.yml`](docker-compose.example.yml)).

Quick start with OIDC:

```yml
services:
  convertx:
    image: ghcr.io/nidplays/convertx-cc:latest
    ports:
      - "3000:3000"
    environment:
      - OIDC_ISSUER_URL=https://your-provider.example.com
      - OIDC_CLIENT_ID=your-client-id
      # - OIDC_CLIENT_SECRET=your-client-secret # only for confidential clients
      - OIDC_REDIRECT_URI=https://convertx.example.com/callback/oidc
      - OIDC_BUTTON_TEXT=Sign in with PocketID
      # - OIDC_ONLY=true # disable email/password login
    volumes:
      - ./data:/app/data
```

Register `OIDC_REDIRECT_URI` (ending in `/callback/oidc`) in your provider's client settings with the `openid`, `email` and `profile` scopes. See [OIDC Authentication](#oidc-authentication-optional) below for details and [OIDC-TESTING.md](OIDC-TESTING.md) for a testing guide.

Everything below this line is the upstream ConvertX README.

---

![ConvertX](images/logo.png)

# ConvertX

[![Docker](https://github.com/C4illin/ConvertX/actions/workflows/docker-publish.yml/badge.svg?branch=main)](https://github.com/C4illin/ConvertX/actions/workflows/docker-publish.yml)
[![ghcr.io Pulls](https://img.shields.io/badge/dynamic/json?logo=github&url=https%3A%2F%2Fipitio.github.io%2Fbackage%2FC4illin%2FConvertX%2Fconvertx.json&query=%24.downloads&label=ghcr.io%20pulls&cacheSeconds=14400)](https://github.com/C4illin/ConvertX/pkgs/container/ConvertX)
[![Docker Pulls](https://img.shields.io/docker/pulls/c4illin/convertx?style=flat&logo=docker&label=dockerhub%20pulls&link=https%3A%2F%2Fhub.docker.com%2Frepository%2Fdocker%2Fc4illin%2Fconvertx%2Fgeneral)](https://hub.docker.com/r/c4illin/convertx)
[![GitHub Release](https://img.shields.io/github/v/release/C4illin/ConvertX)](https://github.com/C4illin/ConvertX/pkgs/container/convertx)
![GitHub commits since latest release](https://img.shields.io/github/commits-since/C4illin/ConvertX/latest)
![GitHub repo size](https://img.shields.io/github/repo-size/C4illin/ConvertX)
![Docker container size](https://ghcr-badge.egpl.dev/c4illin/convertx/size?color=%230375b6&tag=latest&label=image+size&trim=)

<a href="https://trendshift.io/repositories/13818" target="_blank"><img src="https://trendshift.io/api/badge/repositories/13818" alt="C4illin%2FConvertX | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

<!-- ![Dev image size](https://ghcr-badge.egpl.dev/c4illin/convertx/size?color=%230375b6&tag=main&label=dev+image&trim=) -->

A self-hosted online file converter. Supports over a thousand different formats. Written with TypeScript, Bun and Elysia.

## Features

- Convert files to different formats
- Process multiple files at once
- Password protection
- Multiple accounts

## Converters supported

| Converter                                                       | Use case         | Converts from | Converts to |
| --------------------------------------------------------------- | ---------------- | ------------- | ----------- |
| [Inkscape](https://inkscape.org/)                               | Vector images    | 7             | 17          |
| [libjxl](https://github.com/libjxl/libjxl)                      | JPEG XL          | 11            | 11          |
| [resvg](https://github.com/RazrFalcon/resvg)                    | SVG              | 1             | 1           |
| [Vips](https://github.com/libvips/libvips)                      | Images           | 45            | 23          |
| [libheif](https://github.com/strukturag/libheif)                | HEIF             | 2             | 4           |
| [XeLaTeX](https://tug.org/xetex/)                               | LaTeX            | 1             | 1           |
| [Calibre](https://calibre-ebook.com/)                           | E-books          | 26            | 19          |
| [LibreOffice](https://www.libreoffice.org/)                     | Documents        | 41            | 22          |
| [ONLYOFFICE](https://www.onlyoffice.com/)                       | Office documents | 33            | 28          |
| [Oxi](https://github.com/Ryujiyasu/oxi)                         | Word documents   | 3             | 2           |
| [Dasel](https://github.com/TomWright/dasel)                     | Data Files       | 5             | 4           |
| [DjVuLibre](https://djvu.sourceforge.net/)                      | Documents        | 2             | 2           |
| [Pandoc](https://pandoc.org/)                                   | Documents        | 43            | 65          |
| [msgconvert](https://github.com/mvz/email-outlook-message-perl) | Outlook          | 1             | 1           |
| VCF to CSV                                                      | Contacts         | 1             | 1           |
| [dvisvgm](https://dvisvgm.de/)                                  | Vector images    | 4             | 2           |
| [ImageMagick](https://imagemagick.org/)                         | Images           | 245           | 183         |
| [GraphicsMagick](http://www.graphicsmagick.org/)                | Images           | 167           | 130         |
| [Assimp](https://github.com/assimp/assimp)                      | 3D Assets        | 77            | 23          |
| [FFmpeg](https://ffmpeg.org/)                                   | Video            | ~472          | ~199        |
| [Potrace](https://potrace.sourceforge.net/)                     | Raster to vector | 4             | 11          |
| [VTracer](https://github.com/visioncortex/vtracer)              | Raster to vector | 8             | 1           |
| [Markitdown](https://github.com/microsoft/markitdown)           | Documents        | 6             | 1           |
| [pdftops](https://poppler.freedesktop.org/)                     | Documents        | 1             | 2           |

<!-- many ffmpeg fileformats are duplicates -->

Any missing converter? Open an issue or pull request!

## Deployment

> [!WARNING]
> If you can't login, make sure you are accessing the service over localhost or https otherwise set HTTP_ALLOWED=true

```yml
# docker-compose.yml
services:
  convertx:
    image: ghcr.io/c4illin/convertx
    container_name: convertx
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - PUID=1000 # user id for file permissions (should match your host user id)
      - JWT_SECRET=aLongAndSecretStringUsedToSignTheJSONWebToken1234 # will use randomUUID() if unset
      # - HTTP_ALLOWED=true # uncomment this if accessing it over a non-https connection
    volumes:
      - ./data:/app/data
```

or

```bash
docker run -p 3000:3000 -e PUID=1000 -e PGID=1000 -v ./data:/app/data ghcr.io/c4illin/convertx
```

Ensure `PUID` and `PGID` match your host user (`id -u` and `id -g`) to avoid permission issues on the mapped `./data` volume. If you get unable to open database file, verify the directory permissions or run `chown -R $USER:$USER path` on the path you choose.

Then visit `http://localhost:3000` in your browser and create your account. Don't leave it unconfigured and open, as anyone can register the first account.

### OIDC Authentication (Optional)

ConvertX supports OpenID Connect (OIDC) authentication with both public and confidential clients, allowing integration with providers like PocketID, Keycloak, Authentik, and others.

#### Public Client Mode (Recommended for most deployments)

Public clients use PKCE (Proof Key for Code Exchange) instead of client secrets, making them suitable for environments where secrets cannot be safely stored.

```yml
# docker-compose.yml with OIDC (Public Client)
services:
  convertx:
    image: ghcr.io/c4illin/convertx
    container_name: convertx
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - JWT_SECRET=aLongAndSecretStringUsedToSignTheJSONWebToken1234
      # OIDC Configuration (Public Client - No Secret)
      - OIDC_ISSUER_URL=https://your-pocketid.example.com
      - OIDC_CLIENT_ID=your-client-id
      - OIDC_REDIRECT_URI=https://convertx.example.com/callback/oidc
      - OIDC_BUTTON_TEXT=Sign in with PocketID
      # - OIDC_ONLY=true # Uncomment to disable email/password login
    volumes:
      - ./data:/app/data
```

#### Confidential Client Mode

If your OIDC provider requires a client secret, you can provide it:

```yml
# docker-compose.yml with OIDC (Confidential Client)
services:
  convertx:
    image: ghcr.io/c4illin/convertx
    container_name: convertx
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - JWT_SECRET=aLongAndSecretStringUsedToSignTheJSONWebToken1234
      # OIDC Configuration (Confidential Client - With Secret)
      - OIDC_ISSUER_URL=https://your-provider.example.com
      - OIDC_CLIENT_ID=your-client-id
      - OIDC_CLIENT_SECRET=your-client-secret
      - OIDC_REDIRECT_URI=https://convertx.example.com/callback/oidc
    volumes:
      - ./data:/app/data
```

**OIDC Setup Notes:**

- **PKCE is always used** for enhanced security, regardless of client type
- Users are auto-provisioned on first OIDC login
- If a user with the same email exists, the OIDC identity is linked to the existing account
- Set `OIDC_ONLY=true` to disable traditional email/password authentication
- The `OIDC_REDIRECT_URI` must be registered in your OIDC provider's client configuration
- For public clients, ensure your OIDC provider allows the Authorization Code flow with PKCE

### Environment variables

All are optional, JWT_SECRET is recommended to be set.

> [!WARNING]
> Never expose the service to the internet with ALLOW_UNAUTHENTICATED or ACCOUNT_REGISTRATION true. Only allow users you trust to access the service.

| Name                         | Default                                            | Description                                                                                                                                                   |
| ---------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JWT_SECRET                   | when unset it will use the value from randomUUID() | A long and secret string used to sign the JSON Web Token                                                                                                      |
| PUID                         | 0 (root)                                           | User ID to run the application process as (it first uses root to chown the files)                                                                             |
| PGID                         | PUID if unset, root if both unset                  | Group ID to run the application process as                                                                                                                    |
| UMASK                        | 002 (when PUID is set)                             | File creation mask for processes and created files                                                                                                            |
| ACCOUNT_REGISTRATION         | false                                              | Allow users to register accounts                                                                                                                              |
| HTTP_ALLOWED                 | false                                              | Allow HTTP connections, only set this to true locally                                                                                                         |
| ALLOW_UNAUTHENTICATED        | false                                              | Allow unauthenticated users to use the service, only set this to true locally                                                                                 |
| AUTO_DELETE_EVERY_N_HOURS    | 24                                                 | Checks every n hours for files older then n hours and deletes them, set to 0 to disable                                                                       |
| WEBROOT                      |                                                    | The address to the root path setting this to "/convert" will serve the website on "example.com/convert/"                                                      |
| BRANDING                     | ConvertX                                           | Custom string that allows you to change the display name of the website in the header (max 26 characters)                                                     |
| FFMPEG_ARGS                  |                                                    | Arguments to pass to the input file of ffmpeg, e.g. `-hwaccel vaapi`. See https://github.com/C4illin/ConvertX/issues/190 for more info about hw-acceleration. |
| FFMPEG_OUTPUT_ARGS           |                                                    | Arguments to pass to the output of ffmpeg, e.g. `-preset veryfast`                                                                                            |
| HIDE_HISTORY                 | false                                              | Hide the history page                                                                                                                                         |
| LANGUAGE                     | en                                                 | Language to format date strings in, specified as a [BCP 47 language tag](https://en.wikipedia.org/wiki/IETF_language_tag)                                     |
| UNAUTHENTICATED_USER_SHARING | false                                              | Shares conversion history between all unauthenticated users                                                                                                   |
| MAX_CONVERT_PROCESS          | 0                                                  | Maximum number of concurrent conversion processes allowed. Set to 0 for unlimited.                                                                            |
| PORT                         | 3000                                               | Application listen port                                                                                                                                       |
| OIDC_ISSUER_URL              |                                                    | OIDC provider issuer URL (e.g., https://your-pocketid.example.com). Setting this enables OIDC authentication                                                  |
| OIDC_CLIENT_ID               |                                                    | OAuth2/OIDC client ID from your OIDC provider                                                                                                                 |
| OIDC_CLIENT_SECRET           |                                                    | OAuth2/OIDC client secret (optional for public clients, PKCE is used automatically)                                                                           |
| OIDC_REDIRECT_URI            |                                                    | OIDC callback URL (e.g., https://convertx.example.com/callback/oidc)                                                                                          |
| OIDC_ONLY                    | false                                              | When true, disable traditional email/password login and only allow OIDC authentication                                                                        |
| OIDC_BUTTON_TEXT             | Sign in with OIDC                                  | Customize the text shown on the OIDC login button                                                                                                             |

### Docker images

There is a `:latest` tag that is updated with every release and a `:main` tag that is updated with every push to the main branch. `:latest` is recommended for normal use.

The image is available on [GitHub Container Registry](https://github.com/C4illin/ConvertX/pkgs/container/ConvertX) and [Docker Hub](https://hub.docker.com/r/c4illin/convertx).

| Image                                  | What it is                       |
| -------------------------------------- | -------------------------------- |
| `image: ghcr.io/c4illin/convertx`      | The latest release on ghcr       |
| `image: ghcr.io/c4illin/convertx:main` | The latest commit on ghcr        |
| `image: c4illin/convertx`              | The latest release on docker hub |
| `image: c4illin/convertx:main`         | The latest commit on docker hub  |

![Release image size](https://ghcr-badge.egpl.dev/c4illin/convertx/size?color=%230375b6&tag=latest&label=release+image&trim=)
![Dev image size](https://ghcr-badge.egpl.dev/c4illin/convertx/size?color=%230375b6&tag=main&label=dev+image&trim=)

<!-- Dockerhub was introduced in 0.9.0 and older releases -->

### Tutorial

> [!NOTE]
> These are written by other people, and may be outdated, incorrect or wrong.

Tutorial in french: <https://belginux.com/installer-convertx-avec-docker/>

Tutorial in chinese: <https://xzllll.com/24092901/>

Tutorial in polish: <https://www.kreatywnyprogramista.pl/convertx-lokalny-konwerter-plikow>

## Screenshots

![ConvertX Preview](images/preview.png)

## Development

0. Install [Bun](https://bun.sh/) and Git
1. Clone the repository
2. `bun install`
3. `bun run dev`

Pull requests are welcome! See open issues for the list of todos. The ones tagged with "converter request" are quite easy. Help with docs and cleaning up in issues are also very welcome!

Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) for commit messages.

## Contributors

<a href="https://github.com/C4illin/ConvertX/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=C4illin/ConvertX" alt="Image with all contributors"/>
</a>

## Star History

<a href="https://github.com/C4illin/ConvertX/stargazers">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=C4illin/ConvertX&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=C4illin/ConvertX&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=C4illin/ConvertX&type=Date" />
 </picture>
</a>
