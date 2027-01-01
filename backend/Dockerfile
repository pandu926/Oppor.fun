FROM rust:1.101.0-bookworm@sha256:2c873f08f668851095c2df73442a1a3097ba696d5a3ad46b05b52b69cf6b2e19 AS build
WORKDIR /app
COPY Cargo.toml Cargo.lock rust-toolchain.toml ./
COPY src ./src
COPY migrations ./migrations
RUN cargo build --locked --release --bins

FROM debian:bookworm-slim@sha256:7c7b2c966bc9ee8cedfeef67e0e279108992c77681fa595db4a9d65c06ccc587 AS runtime
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && rm -rf /var/lib/apt/lists/* \
    && groupadd --gid 10001 oppor && useradd --uid 10001 --gid 10001 --no-create-home oppor
COPY --from=build /app/target/release/oppor-api /usr/local/bin/oppor-api
COPY --from=build /app/target/release/oppor-worker /usr/local/bin/oppor-worker
USER 10001:10001
EXPOSE 8080
ENV HTTP_BIND=0.0.0.0:8080 APP_ENV=production
ENTRYPOINT ["oppor-api"]
