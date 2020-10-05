# PAdES Compliance

We can categorise the signed PDF validation checks on three levels:

1. **PDF** is valid according to the PDF standard
2. **PAdES** Conformance Level: featured in this article and partially covered by the go-pdf-sign/pdfvalidate
3. **Trust**: mentioned in this article and covered by the go-pdf-sign/pdfvalidate

The PAdES ETSI standard only cover number 2. To verify the PAdES conformance level do not assure the validity or trust of the signing certificates or timestamps. 

## PAdES B-B Level Conformance

General Requirements for PAdES Baseline Signatures according to EN 319 142-1 - V1.1.0 sections 6.2 and 6.3

Requirements for signed PDF in PDF standard section 12.8.1 Digital Signatures - General

The go-pdf-sign/pdfvalidate proofs that:
- PAdES: a Signature dictionary is included in the document
- PAdES: a Content entry is found in the Signature dictionary
- PAdES: a ByteRange entry is found in the Signature dictionary

## PAdES B-T Level Conformance

_A PAdES baseline signature conformant to B-T level shall be a baseline signature conformant to B-B level for which a_
_Trust Service Provider has generated a trusted token (time-stamp token) proving that the signature itself actually existed_
_at a certain date and time. _

The go-pdf-sign/pdfvalidate proofs that:
- PAdES: a timestamp is included in the signature object
- Trust: the timestamp is valid (_TODO elaborate_)
- Trust: the certificate signing the timestamp is trusted (according to either default or custom TrustedAnchors list)

## PAdES B-LT Level Conformance (part of the go-pdf-sign signed pdf validation)

_A PAdES baseline signature conformant to B-LT level shall be a baseline signature conformant to B-T level to which_
_values of certificates and values of certificate status used to validate the signature have been added in the DSS and_
_eventually VRI dictionaries._

The go-pdf-sign/pdfvalidate proofs that:
- PAdES: the certificates and revocation information necessary to validate the signature are present in the CMS signature or in the DSS Dictionary
- PAdES: he certificates and revocation information necessary to validate the timestamp are present in the DSS Dictionary
- Trust: The provided OCSP and/or CRLs proof that the timestamp signing certificate has not been revoked
- Trust: the signature is valid (_TODO elaborate_)
- Trust: the signing certificate was trusted in the point of time designated by the signing time (timestamp)
- Trust: the signing certificate is trusted (according to either default or custom TrustedAnchors list)
- Trust: the signed content corresponds indeed to the content designated by the ByteRange
- Trust: the provided OCSP and/or CRLs proof that the signing certificate has not been revoked

## PAdES B-LTA Level Conformance

_A PAdES baseline signature conformant to B-LTA level shall be a baseline signature conformant to B-LT level to_
_which one or more DTS dictionaries have been added. _

To reach B-LTA compliance level, the signed PDF must be additionally timestamped.

These requirements are out of scope for the go-pdf-sign/pdfvalidate.

References:
https://www.adobe.com/content/dam/acom/en/devnet/pdf/pdfs/PDF32000_2008.pdf
https://www.etsi.org/deliver/etsi_ts/119100_119199/11914402/02.01.01_60/ts_11914402v020101p.pdf
https://www.etsi.org/deliver/etsi_en/319100_319199/31914201/01.01.00_30/en_31914201v010100v.pdf
