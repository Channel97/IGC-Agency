# IGC Agency Website

A static IGC Agency website ready for hosting and Docker deployment.

## Included

- Sticky follow-along navigation
- Scroll progress bar
- Home, Services, About, Accreditation, Visit Us, and Contact sections
- Official accreditation PDF links in the Accreditation section
- Dockerfile using Nginx

## Accreditation PDFs

The PDF files are stored in:

```text
downloads/
```

The website includes both **Open PDF** and **Download** links. The Open PDF buttons use `target="_blank"`, so the PDFs open in the browser. On Windows, they will open in Microsoft Edge when Edge is the default browser or PDF handler.

## Run with Docker

```bash
docker build -t igc-agency-site .
docker run -d -p 8080:80 --name igc-agency igc-agency-site
```

Then open:

```text
http://localhost:8080
```

## Stop the container

```bash
docker stop igc-agency
docker rm igc-agency
```

## Hosting

For a normal hosting service, upload the full contents of this folder, including the `downloads` folder.
