FROM alpine:3.21

# Layer caching test: this layer should show CACHED on subsequent builds
# when nothing in the Dockerfile changes.
RUN apk add --no-cache curl

RUN echo "hello" > /hello.txt
CMD ["cat", "/hello.txt"]
