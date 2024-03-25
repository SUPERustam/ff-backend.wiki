# Finance
T4 better than A100 (10GB slice) in both performance and cost.

### Performance:
- T4 16gb vs A100 10gb

### Cost (for 50$ in month):

- A100-10GB: 1$/hour * 50 = 50 hours
- T4: 20 $ per 5 hours (4$/hour) + 8$ per 5 hours (1.6 $/hour) + 22 $ per 55 hours (0.4$/hour) = 65 hours

![telegram-cloud-photo-size-2-5422379912255363434-y](https://github.com/SUPERustam/ff-backend/assets/64551202/3a630736-91de-4832-8012-7181df44bc6e)

# Our Boost Efficiency 
Old:

![telegram-cloud-photo-size-2-5193182044816005875-y](https://github.com/SUPERustam/ff-backend/assets/64551202/abc7f41c-9da9-4ce8-9868-a16ee51eb795)

New ([PR#54](https://github.com/ffmemes/ff-backend/pull/54)):

![telegram-cloud-photo-size-2-5193182044816005876-y](https://github.com/SUPERustam/ff-backend/assets/64551202/044d66fe-4f61-4d89-8135-9de248ad65c6)


```
Old:
3183 - 2087 = 1096 (success OCR images per 24 hours)

New:
2018 - 464 = 1554 (success OCR images per 24 hours) 
Boost +50% against old system.

(60 * 60 + 8 * 60 + 2.14) / 1554 ~= 2.627 (seconds/one success OCR image)
For our budget (50$ with T4): 65 * 60 * 60 / 2.657 = 89074 (pictures)
```