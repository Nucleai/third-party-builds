# third-party-builds

Prebuilt third-party binary artifacts used by Docker builds, including versioned GDAL and Apache Arrow stacks packaged for reproducible reuse.

# Instructions
## Uploading new artifact
```
REPO="Nucleai/third-party-builds"
TAG="any_tag"  # for example: "gdal-arrow-stack"
ARTIFACT="path/to/the/file"
UPLOAD_CHECKSUM=true  # Set to false to skip checksum

ASSETS=("$ARTIFACT")

if [[ "$UPLOAD_CHECKSUM" == "true" ]]; then
    CHECKSUM="${ARTIFACT}.sha256"
    sha256sum "$ARTIFACT" > "$CHECKSUM"
    sha256sum -c "$CHECKSUM" || exit 1
    ASSETS+=("$CHECKSUM")
fi

gh release create "$TAG" \
    "${ASSETS[@]}" \
    --repo "$REPO" \
    --title "$TAG" \
    --notes "Any release notes"
```
## Downloading artifact
```
URL="https://github.com/Nucleai/third-party-builds/releases/download/${TAG}/${ARTIFACT}"
curl -L "$URL" -o "$ARTIFACT"

# Optional - validate checksum
curl -L "${URL}.sha256" -o "${ARTIFACT}.sha256"
sha256sum -c "${ARTIFACT}.sha256"

```
