# =====================================================================
# L-009 HERMETIC OFFLINE BUILD (DocuSeal 3.4.1, AGPL-3.0). Run by build_kit's
# L-009 buildx:  docker buildx build --network=none --attest ... --push <ctx>
#
# Pinned-public-base + fully-vendored (no network at build). ALPINE build: instead
# of an offline apk repo (which hits a local-repo version quirk), we overlay the
# RUNTIME SYSTEM DIRS captured online from the vendor build stage onto the identical
# pinned base — version-consistent by construction, no apk at build.
#   - ruby:4.0.10-alpine pinned BY DIGEST (musl base; REQUIRED — DocuSeal's patched
#     PDFium exists only for musl; onnxruntime + leptonica are apk packages)
#   - runtime-rootfs.tar.gz : /usr /lib /etc /var /sbin /bin from the online build,
#     AFTER `apk upgrade` (Alpine's security fixes) + the runtime libs (libpq/vips/
#     redis/onnxruntime/leptonica/jemalloc/fonts/fontconfig) + libpdfium + the docuseal user +
#     openssl_legacy.cnf + apk db — NO /usr/local
#   - bundle/rubygems/app/fonts.tar.gz : the ALREADY-BUILT gems (native-compiled),
#     Ruby's gem dir with its own json / net-imap PURGED (4.0.10: json 2.18.3, net-imap 0.6.4.1), the app
#     (Vue/Tailwind packs, bootsnap cache, onnx model), and the font files.
# Dockerfile and Dockerfile.offline are copies of Dockerfile.offline.pinned.
# =====================================================================
FROM ruby:4.0.10-alpine@sha256:da0116fbea65c7c2f0c9d1c2d4e1e6932df1e9282683d9c4d7123f29323a2c67
ARG SOURCE_DATE_EPOCH=1796329616
ENV RAILS_ENV=production \
    BUNDLE_WITHOUT="development:test" \
    OPENSSL_CONF=/etc/openssl_legacy.cnf \
    HOME=/home/docuseal \
    WORKDIR=/data/docuseal \
    VIPS_MAX_COORD=17000 \
    VIPS_BLOCK_UNTRUSTED=1 \
    MALLOC_CONF=dirty_decay_ms:1000,narenas:2,background_thread:true
# MALLOC_CONF: upstream 3.4.1's own ENV (its Dockerfile keeps `LD_PRELOAD=/usr/lib/libjemalloc.so.2` commented out, so
# jemalloc is installed and not preloaded; this image does the same).

# Lay down the vendored trees with `ADD` (buildkit NATIVE tar extraction) — NOT a
# `RUN tar`, which would use the image's busybox to overwrite /bin mid-extraction and
# clobber the very busybox running the extraction (observed: silent no-op of later
# tars + lost applet symlinks). ADD extracts natively, preserving uid/gid + symlinks,
# never touching the running shell's binaries.
#   1) runtime system dirs (upgraded packages + docuseal user + runtime libs + openssl legacy + libpdfium)
ADD vendored/docuseal-src/runtime-rootfs.tar.gz /
#   2) drop the base's gem dir (its vulnerable json 2.18.3 / net-imap 0.6.4.1 on 4.0.10) before
#      laying down the PURGED set
RUN rm -rf /usr/local/lib/ruby/gems/4.0.0
#   3) built gems, purged default gems, the app (packs/bootsnap/onnx), fonts
ADD vendored/docuseal-src/bundle.tar.gz /usr/local/
ADD vendored/docuseal-src/rubygems.tar.gz /usr/local/lib/ruby/gems/
ADD vendored/docuseal-src/app.tar.gz /
ADD vendored/docuseal-src/fonts.tar.gz /
#   4) CVE floors on what the overlay laid down (Dockerfile.vendor checks the same list after its `apk upgrade`): a
#      stale vendored runtime-rootfs fails here instead of shipping the old package. apk only reads its installed
#      database (no network); a package the image does not carry has nothing to fix. Ruby is the base image's own
#      (/usr/local, not in the overlay): at least 4.0.10, the fix for CVE-2026-97229 (critical, CISA KEV) and GHSA-34m4-m9fh-gqp5, GHSA-7x2q-68qv-6p8x, GHSA-3p8q-wmhx-vm2w (critical, 2026-11-18).
RUN for want in libexpat:2.10.0-r0 libpq:18.7-r0 libssl3:3.5.9-r1 zlib:1.4-r0 musl:1.2.6-r3 tiff:4.7.2-r0 pcre2:10.49-r0 nghttp2-libs:1.70.0-r0 libx11:1.8.14-r0 libxrender:0.9.13-r0 libcurl:8.23.0-r0 curl:8.23.0-r0 libxml2:2.13.9-r5; do \
      p=${want%%:*}; v=${want#*:}; have=$(apk list --installed "$p" 2>/dev/null | sed -n "s/^$p-\([0-9][^ ]*\) .*/\1/p"); \
      [ -z "$have" ] || apk version -t "$have" "$v" | grep -q '[>=]' || { echo "vendored runtime-rootfs carries $p $have < $v" >&2; exit 1; }; \
    done; \
    ruby -e 'v = Gem::Version.new(RUBY_VERSION); abort("ruby #{v} < 4.0.10 (CVE-2026-97229, GHSA-34m4-m9fh-gqp5)") if v < Gem::Version.new("4.0.10")' || exit 1; \
    ln -sf /usr/lib/libonnxruntime.so.1 "$(find /usr/local/bundle/gems -maxdepth 3 -path '*onnxruntime-*/vendor/*.so' | head -1)" 2>/dev/null || true; \
    fc-cache -f 2>/dev/null || true; \
    mkdir -p /data/docuseal /app/log /app/tmp && chown -R docuseal:docuseal /data/docuseal /app

WORKDIR /data/docuseal
EXPOSE 3000
RUN : "${SOURCE_DATE_EPOCH:?}" && \
    rm -rf /var/log/dpkg.log /var/log/alternatives.log /var/log/apt /var/cache/ldconfig/aux-cache /var/cache/fontconfig
# >>> readystack OCI labels: strategies/docuseal.json image_labels plus the standard OCI labels,
# the set a generated kit carries (gen_dockerfile.label_lines). Written by scripts/kit_migrations.py;
# scripts/retarget.py re-renders it with every retarget. Never edit it by hand.
LABEL org.opencontainers.image.title="DocuSeal"
LABEL org.opencontainers.image.description="DocuSeal document signing on Alpine (upstream's base): non-root Puma with embedded Sidekiq and Redis, SQLite by default"
LABEL org.opencontainers.image.version="3.4.1-CE-alpine-r1"
LABEL org.opencontainers.image.licenses="AGPL-3.0-only"
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/docuseal"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
LABEL readystack.product="docuseal"
LABEL readystack.edition="CE"
LABEL readystack.build_method="source-rebuild-ruby"
LABEL com.readystack.license.disclosure="This image includes DocuSeal (https://github.com/docusealco/docuseal), licensed under AGPL-3.0-only with an additional term under section 7(b) (LICENSE_ADDITIONAL_TERMS): a covered work must retain the original DocuSeal attribution in interactive user interfaces, and this image retains it. Modifications: the build writes the release version (3.4.1) into .version, which upstream's tag ships empty and upstream's own release workflow fills the same way, and raises websocket-driver in Gemfile.lock from 0.8.2 to a release that fixes CVE-2026-140011, CVE-2026-140015 and CVE-2026-140016 (websocket-extensions, which it requires, moves with it); full diff of every upstream file the build changes at https://readystack.dev/source/docuseal/3.4.1/docuseal-3.4.1-readystack.patch. The image leaves out files of upstream's tree the running application does not load (tests, documentation and development configuration among them). Operating-system packages come from Alpine's archive, unmodified."
LABEL org.opencontainers.image.revision="50e7ff77b78971eca82ba9a11a44288bfea9e021"
LABEL readystack.upstream.source="https://github.com/docusealco/docuseal"
LABEL org.opencontainers.image.url="https://readystack.dev/products/docuseal"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/docuseal#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
# <<< readystack OCI labels
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s \
  CMD curl -fsS -o /dev/null http://127.0.0.1:3000/up || exit 1
USER docuseal
CMD ["/app/bin/bundle", "exec", "puma", "-C", "/app/config/puma.rb", "--dir", "/app"]
