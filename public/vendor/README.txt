Third-party libraries served from this site instead of public CDNs (v3.42.0, P1-13).
Copied unmodified from the npm packages: jspdf@2.5.1 (dist/jspdf.umd.min.js), chart.js@4.4.1 (dist/chart.umd.js),
firebase@10.13.2 (firebase-*-compat.js - the same builds www.gstatic.com/firebasejs/10.13.2/ serves).
index.html loads each with an integrity= (SRI sha384) hash; to upgrade a library, add a new versioned folder
and update both the src and the integrity hash (openssl dgst -sha384 -binary FILE | openssl base64 -A).
