FROM python

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /app

COPY requirements.txt .

RUN uv pip install --system -r requirements.txt

ENTRYPOINT [ "bash" ]