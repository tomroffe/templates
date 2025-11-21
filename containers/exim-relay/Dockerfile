FROM alpine:3.22

# Install Exim and useful tools
RUN apk add --no-cache \
  exim=4.98.2-r0 \
  exim-utils=4.98.2-r0 \
  exim-scripts=4.98.2-r0 \
  opendmarc=1.4.2-r1 \
  libspf2=1.2.11-r4 \
  perl=5.40.3-r0 \
  ca-certificates=20250911-r0 \
  && rm -rf /var/cache/apk/*

# Create required directories for mount points
# RUN mkdir -p /etc/exim/dkim \
#   /etc/exim/certs \
#   /var/log/exim \
#   /var/spool/exim/db \
#   /var/spool/exim/input \
#   /var/spool/exim/msglog \
#   && chown exim:exim /var/log/exim \
#   && chmod 777 /var/log/exim \
#   && chown -R exim:exim /var/spool/exim \
#   && chmod 700 /var/spool/exim

# Optional but common: make the log directory world-writable (works everywhere)
# && chmod 777 /var/log/exim

# Copy config
COPY conf/exim.conf /etc/exim/exim.conf
RUN chmod 644 /etc/exim/exim.conf

# Log to stdout/stderr (this now works because the directory is writable)
RUN ln -sf /dev/stdout /var/log/exim/mainlog \
  && ln -sf /dev/stderr /var/log/exim/paniclog \
  && ln -sf /dev/stderr /var/log/exim/rejectlog

# # Exim needs a valid passwd entry for the exim user
# RUN echo "exim:x:100:100:Exim Mailer:/var/spool/exim:/bin/false" >> /etc/passwd
#

USER exim
# Expose standard ports
EXPOSE 25 465 587

# Healthcheck
HEALTHCHECK --interval=60s --timeout=10s --start-period=60s --retries=3 \
  CMD exim -bt root@besafety.co.uk >/dev/null || exit 1

# Start Exim in foreground
CMD ["/usr/sbin/exim", "-bd", "-v", "-q30m"]
