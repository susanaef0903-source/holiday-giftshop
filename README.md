# Holiday Giftshop

**Can a shopping agent find a gift someone will keep?**

I used Google's agent evaluation workshop to explore how a recommendation can sound convincing and still miss a recipient's requirements. I built an offline replay so you can test your choices against two recorded shoppers.

## Try it

Download index.html and open it in a browser. Choose a recipient, review the request and pick a product. Switch to Final test to see eight new requests. All 200 products are fictional. No orders are sent.

## Results from the workshop recordings

| Requests | First shopper | Improved shopper |
| :--- | ---: | ---: |
| Practice | 0 of 8 | 8 of 8 |
| Final test | 1 of 8 | 8 of 8 |

The replay checks the chosen product against the accepted items for each request. The final set helps check whether the improvement carries over to new examples. Eight cases are too few to predict real customer satisfaction.

## Credits

I ran the Google Cloud workshop and created this browser replay using the fictional catalog and example orders from [Google's Agent Eval Workshop](https://github.com/gca-americas/agent-eval-workshop). The scores describe those recordings. Opening the replay does not run a live model.

[Holiday Giftshop codelab](https://codelabs.developers.google.com/codelabs/agent-evals-holiday-giftshop/instructions)

Sue Fernandez Rivera · DevFest 2026
