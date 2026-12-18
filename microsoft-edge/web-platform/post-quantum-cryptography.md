---
title: Prepare your website for post-quantum cryptography in Microsoft Edge
description: Prepare your website for post-quantum cryptography in Microsoft Edge.
author: MSEdgeTeam
ms.author: msedgedevrel
ms.topic: article
ms.service: microsoft-edge
ms.date: 12/18/2026
---
# Prepare your website for post-quantum cryptography in Microsoft Edge

Check your website's certificate chain before Mar. 15, 2027.  If a publicly trusted certification authority (CA) in the chain uses an ECDSA P-256 key, replace the chain before that date.  The certificate trust change also applies to apps that use Microsoft Edge WebView2.

Microsoft Edge already uses hybrid post-quantum key exchange by default when connecting to websites that support it.  The certificate trust change is a separate step in the move to post-quantum cryptography.

This article is for website owners and web developers.  If you're an IT admin who manages Microsoft Edge in an organization, or if your organization uses private certification authorities, see [Prepare your organization for post-quantum cryptography in Microsoft Edge](/deployedge/microsoft-edge-post-quantum-cryptography).


<!-- ====================================================================== -->
## Upcoming changes to certificate trust

By Mar. 15, 2027, Microsoft Edge plans to stop trusting website certificates if any CA certificate in the publicly trusted chain has an ECDSA P-256 public key.  Users who visit an affected website will see a full-page certificate warning.

Check both the intermediate CA certificates and the root CA certificate.  This change doesn't require you to replace an ECDSA P-256 key in your website's own certificate, but Microsoft recommends replacing that key when you update the chain.


<!-- ====================================================================== -->
## Check whether your website is affected

To check the certificate chain that Microsoft Edge uses for your website:

1. Open your website in Microsoft Edge.  Right-click the page, and then select **Inspect**.  DevTools opens.

1. On the **Activity Bar**, select **Security**.  If **Security** isn't visible, select it from **More Tools**.

1. In the **Security overview** page, click the **View certificate** button.  The **Certificate Viewer** opens.

1. On the **Details** tab, select each intermediate CA certificate and the root CA certificate in the certificate hierarchy.  Check whether its public key uses the P-256 curve, also known as `secp256r1` or `prime256v1`.

   Check the public key, not the signature algorithm.  The signature algorithm describes how the issuer signed the certificate, not which public key the certificate contains.

   Repeat the check for other HTTPS origins that your website uses, such as APIs and content delivery networks (CDNs).  To inspect an origin without leaving the page, see [View origin details](../devtools/security/index.md#view-origin-details) in _Understand security issues using the Security tool_.


<!-- ====================================================================== -->
## Update your website's certificate chain

If a publicly trusted CA certificate in the chain uses an ECDSA P-256 key, update the chain before Mar. 15, 2027:

1. Ask your CA or hosting provider for a replacement website certificate with no ECDSA P-256 CA keys in its chain.  Microsoft recommends choosing a CA that complies with CNSA 1.0; see [RFC 9151: Commercial National Security Algorithm (CNSA) Suite Profile for TLS and DTLS 1.2 and 1.3](https://www.rfc-editor.org/rfc/rfc9151).

1. Install the replacement certificate and any required intermediate certificates where your site terminates TLS, such as on a web server, load balancer, or CDN.

1. Inspect the new chain in Microsoft Edge to confirm that no CA certificate in the publicly trusted chain uses an ECDSA P-256 key.

1. Test your website and the HTTPS origins that it uses.  If your site runs in WebView2 apps, test it in those apps too.


<!-- ====================================================================== -->
## Enable post-quantum key exchange

Hybrid post-quantum key exchange helps protect HTTPS traffic that an attacker might record now and try to decrypt later.
Configure your web server or TLS termination service to support the X25519MLKEM768 hybrid key exchange group for TLS 1.3; see [RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/info/rfc10024).

To check which group Microsoft Edge negotiated:

1. In DevTools, in the **Security** tool, under **Secure origins** in the tree on the left, select your site's origin.

1. Under **Connection**, check whether **Key exchange** shows `X25519MLKEM768`.  You can also use TLS diagnostics from your server or hosting provider to check the negotiated group.


<!-- ====================================================================== -->
## Prepare for post-quantum authentication

Hybrid key exchange protects the confidentiality of a connection.  Post-quantum authentication helps verify the identity of a website.

Microsoft is working with CAs and the Microsoft Trusted Root Program to add support for [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) in early 2027.  For updates, see [Microsoft Edge release notes for Stable and Extended Stable Channels](/deployedge/microsoft-edge-relnote-stable-channel).


<!-- ====================================================================== -->
## See also

* [Prepare your organization for post-quantum cryptography in Microsoft Edge](/deployedge/microsoft-edge-post-quantum-cryptography) - For IT admins.
* [Post-quantum certificate changes coming to Microsoft Edge](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/) in the _Microsoft Edge Blog_.
* [Microsoft to Remove Trust in ECDSA P-256 Root Certificates](https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md#microsoft-to-remove-trust-in-ecdsa-p-256-root-certificates) in the _Microsoft Trusted Root Program announcements_.
