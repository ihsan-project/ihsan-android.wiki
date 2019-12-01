We've given this a lot of thought because protecting the privacy of our users is necessary for Khatm to achieve our goals. We ended up landing on a simple scheme for authorizing users to use our services, but with a lot of best practices, and a set of guidelines, to help us continue to scale into a global organization.

## Guidelines

We'll begin here to set the context to help you understand why we have made technical decisions that will limit what we are able to do.

The following rules make things more challenging for us, but also protects us and our users from identity theft and other forms of information abuse,
- Rely on the platform providers.
- Do not store personally identifiable information such as DOB, gender, or location.
- Do not touch financial information or transactions through our platform.

## Relying on Platform Providers and SSO

Google and Apple, who are not only the application services we use but also the operating systems that our mobile client users are on, are able and willing to provide the best security they can. By relying only on the platform providers for authentication, our authorization system for our Khatm platform services can remain simple. 

In worst-case scenario, if there is a data breach in our databases, user password information cannot be decoded because we don't collect any. We aim to achieve two security principles, **patternless** and **worthless**. We hope to be worthless and uninteresting for anyone wishing to maliciously profit from the people who use our services.

## Personally Identifiable Information

Retaining personally identifiable information is becoming a larger security risk due to machine learning. Remember the security principle of patternless? If we stored passwords in our servers, even with some form of encryption, it would take a short amount of time to reverse-engineer our encryptions and see the text of your password.

But, that's not where it ends. They can then feed your password into a machine learning system with other data such as your DOB and location information (which we have a rule about not retaining), and then instigate phishing attacks on other services you use (like banking) with smart auto-generated passwords.

### Financial Information

Losing your digital information to companies like Cambridge Analytica is bad, it's a pain to secure all your services again, and the long term consequences are emotionally challenging. But what would physically damage you and your family immediately can be loss of financial security. 

Keeping up with PCI compliance is no joke, so we aim to avoid knowing any of your financial information. Here our platform providers save the day yet again by providing payment systems through our mobile applications.

## Data breach procedures

In the event of a breach of data, the following actions will be taken **immediately**,
- Regenerate and update tokens for
  - Database credentials
  - SSO client tokens
  - Continuous Integration/Deployment service access
  - Platform Developer access to Cloud Services
- Revoke all user access tokens to force them to reauthenticate
- Find the security vulnerabilities exploited and make changes to secure the system