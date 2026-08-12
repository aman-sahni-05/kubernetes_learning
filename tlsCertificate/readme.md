openssl genrsa -out dev-user.key 2048           -           generate private key for user
openssl req -new -key dev-user.key -out dev-user.csr -subj "/CN=dev-user/O=developers"          -           create a CSR
cat myuser.csr | base64 | tr -d "\n"            -           encode csr into base64
create csr.yaml and apply           -           kubectl apply -f csr.yaml
kubect get csr          -           show csr request
kubectl certificate approve myuser          -           you manually approve
