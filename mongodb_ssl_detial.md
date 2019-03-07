### MongoDB
#### MongoDB SSL Keys.
Key|Value|Description
:----|:----:|:----
mongodb_ssl_ca_dir|`Certificate Authority Directory`|The full path of the directory containing the certification files that you use to verify the server. This setting enables the driver to access multiple certification files for SSL verification.
mongodb_ssl_ca_file|`Certificate Authority File`|Specifies the certification file that contains the root certificate chain from the Certificate Authority. Specify the file name of the certification file using relative or absolute paths.
mongodb_ssl_ca_crl_file|`Certificate Revocation List (CRL) File`|Certificate Revocation List (CRL) file will be using for verification.
mongodb_ssl_allow_self_signed|`TRUE` or `FALSE`|Allow self signed certification or not.
mongodb_ssl_pem_file|`Certification File Path`|Specifies the certification file that contains both the TLS/SSL certificate and key. Specify the file name of the certification file using relative or absolute paths.
mongodb_ssl_pem_pwd|`Password`|The password to de-crypt the certificate-key file, if the certificate-key file is encrypted. 