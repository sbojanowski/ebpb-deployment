FROM nginx

# Copy Nginx server configuration
COPY assets/nginx.conf /etc/nginx/nginx.conf

# Copy ebpb certificates
RUN mkdir -p /etc/ssl/certs
COPY certs/ebpb* /etc/ssl/certs/

VOLUME /etc/ssl/certs/ebpb.cert
VOLUME /etc/ssl/certs/ebpb.key