We should be able to deduce everything based on a single environment setting:

       BITMAELUM_ROOT=/opt/bitmaelum

if the environment is not set, it defaults to the current working directory.

Finding the server and client configuration:

1. If -c or --config is set, use this (error on file not found)
2. if BITMAELUM_ROOT is set, check if `${BITMAELUM_ROOT}/server-config.yml` is set (or fallthrough)
3. check if ~/.bitmaelum/server-config.yml is set (or fallthrough)
4. check if /etc/bitmaelum/server-config.yml is set (or fallthrough)
5. Error


# Files and paths

     # Binaries
     /bin/bm-server    ; serv
     /bin/bm-client    ; mail client to send and receive mails
     /bin/bm-config    ; configure your server (and client if needed)

     # Paths and files that are configured (server config)
     ${CONFIG}/etc/server.cert     ; PEM x509 certificate
     ${CONFIG}/etc/server.key      ; PEM x509 key
     ${CONFIG}/messagedb           ; Path to messages
     ${CONFIG}/resolvercache       ; Path to resolver cache

     # Paths and files that are configured (client config)
     ~/bitmealum/accounts          ; Path to encrypted accounts
     ${CONFIG}/resolvercache       ; Path to resolver cache
