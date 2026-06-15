FROM node:24.14.0 AS builder

WORKDIR /app

# install bun only for package management
RUN curl -fsSL https://bun.sh/install | bash
ENV PATH="/root/.bun/bin:$PATH"

COPY package.json bun.lockb* ./

# RUN bun install

COPY . .

RUN bun run build