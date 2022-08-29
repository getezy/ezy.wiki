## How TLS works
The best comic-article to understand [how TLS works](https://howhttps.works/).

## gRPC connection types

There are three types for gRPC connections you can use
1. Insecure (all data transmitted without encryption)
2. Server-Side TLS (browser like encryption, where only the server provides TLS certificate to the client)
3. Mutual TLS (most secure, both the server and the client provides there certificates to each other)

## Creating Self-Signed certificates
_Optional, you can use CA_

```bash
rm *.pem
rm *.srl
rm *.cnf

# 1. Generate CA's private key and self-signed certificate
openssl req -x509 -newkey rsa:4096 -days 365 -nodes -keyout ca-key.pem -out ca-cert.pem -subj "/C=FR/ST=Occitanie/L=Toulouse/O=Test Org/OU=Test/CN=*.test/emailAddress=test@gmail.com"

echo "CA's self-signed certificate"
openssl x509 -in ca-cert.pem -noout -text

# 2. Generate web server's private key and certificate signing request (CSR)
openssl req -newkey rsa:4096 -nodes -keyout server-key.pem -out server-req.pem -subj "/C=FR/ST=Ile de France/L=Paris/O=Server TLS/OU=Server/CN=*.tls/emailAddress=tls@gmail.com"

# Remember that when we develop on localhost, It’s important to add the IP:0.0.0.0 as an Subject Alternative Name (SAN) extension to the certificate.
echo "subjectAltName=DNS:*.tls,DNS:localhost,IP:0.0.0.0" > server-ext.cnf
# Or you can usee localhost DNS and grpc.ssl_target_name_override variable
# echo "subjectAltName=DNS:localhost" > server-ext.cnf

# 3. Use CA's private key to sign web server's CSR and get back the signed certificate
openssl x509 -req -in server-req.pem -days 60 -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out server-cert.pem -extfile server-ext.cnf

echo "Server's signed certificate"
openssl x509 -in server-cert.pem -noout -text

# 4. Generate client's private key and certificate signing request (CSR)
openssl req -newkey rsa:4096 -nodes -keyout client-key.pem -out client-req.pem -subj "/C=FR/ST=Alsace/L=Strasbourg/O=PC Client/OU=Computer/CN=*.client.com/emailAddress=client@gmail.com"

# Remember that when we develop on localhost, It’s important to add the IP:0.0.0.0 as an Subject Alternative Name (SAN) extension to the certificate.
echo "subjectAltName=DNS:*.client.com,IP:0.0.0.0" > client-ext.cnf

# 5. Use CA's private key to sign client's CSR and get back the signed certificate
openssl x509 -req -in client-req.pem -days 60 -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out client-cert.pem -extfile client-ext.cnf

echo "Client's signed certificate"
openssl x509 -in client-cert.pem -noout -text
```

## gRPC

### Implementing Server-Side encryption

```ts
import { Server, ServerCredentials } from '@grpc/grpc-js';
import * as fs from 'fs';

const serverCert = fs.readFileSync(path.resolve(__dirname, '../certs/server-cert.pem'));
const serverKey = fs.readFileSync(path.resolve(__dirname, '../certs/server-key.pem'));

const serverCredentials = ServerCredentials.createSsl(
  null,
  [
    {
      cert_chain: serverCert,
      private_key: serverKey,
    },
  ],
  false
);

const server = new Server();

server.addService(...);

server.bindAsync('0.0.0.0:4000', serverCredentials, () => {
  server.start();

  console.log('gRPC server started on 0.0.0.0:4000');
});
```

### Implementing Mutual encryption

```ts
import { Server, ServerCredentials } from '@grpc/grpc-js';
import * as fs from 'fs';

const rootCert = fs.readFileSync(path.resolve(__dirname, '../certs/ca-cert.pem'));
const serverCert = fs.readFileSync(path.resolve(__dirname, '../certs/server-cert.pem'));
const serverKey = fs.readFileSync(path.resolve(__dirname, '../certs/server-key.pem'));

const serverCredentials = ServerCredentials.createSsl(
  rootCert,
  [
    {
      cert_chain: serverCert,
      private_key: serverKey,
    },
  ],
  true
);

const server = new Server();

server.addService(...);

server.bindAsync('0.0.0.0:4000', serverCredentials, () => {
  server.start();

  console.log('gRPC server started on 0.0.0.0:4000');
});
```

## gRPC-Web

Read the grpc.io blog post about [The state of gRPC-web](https://grpc.io/blog/state-of-grpc-web/)

```markdown
## Compatibility Issues 
Of course, with two different proxies also come compatibility issues.
Fortunately, these have recently been ironed out, so you can expect to use either client with either proxy.
```