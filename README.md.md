# Kasim Syed Anwar

**Backend Software Engineer** · Chennai, India · [LinkedIn](https://www.linkedin.com/in/kasimsyedanwar)

At Evernorth Health Services, I built REST APIs in TypeScript and Node.js to manage healthcare consent preferences. I also improved a pipeline that used AWS Lambda to process CSV files from Amazon S3 and store the results in DynamoDB.

I'm especially interested in what happens when one part of a system fails. How can a support system keep track of who needs to be notified if the notification service goes offline during a ticket assignment?

## Selected projects

### [SupportDesk Pro](https://github.com/kasimsyedanwar/SupportDesk-Pro-Backend) · Customer support API

I used the transactional outbox pattern to save each ticket assignment and its notification event in a single PostgreSQL transaction. A worker can then process the event separately. The API also enforces role and ownership checks for customers, agents and administrators.

### [CloudMart](https://github.com/kasimsyedanwar/cloudmart-backend) · Multi-vendor e-commerce API

I built APIs for inventory, carts and checkout. Vendors can trace stock changes. A mock payment flow lets developers test how successful and failed payments affect an order.

### [HookRelay](https://github.com/kasimsyedanwar/hookrelay) · Webhook delivery service · In development

My local prototype sends a test event to an HTTP receiver and distinguishes a successful delivery from a server error or a failed connection. I'm working toward persistent delivery tracking and retries.

## Tools I use

- **Backend** — TypeScript, JavaScript, Node.js, Express.js
- **Data** — PostgreSQL, Prisma, DynamoDB
- **Cloud** — AWS Lambda, Amazon S3, CloudWatch
- **Testing** — Jest, Supertest

I'm open to backend engineering and SDE-1 roles. [Get in touch on LinkedIn](https://www.linkedin.com/in/kasimsyedanwar).
