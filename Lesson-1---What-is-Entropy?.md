# What is Entropy
Entropy is a measure of disorder(1). Entropy is an indicator of how messy your data is(2). For example, water in its three states, solid, liquid, and gas, has different **entropies**:
* The molecules in ice have to stay in a lattice, as it is a rigid system, so ice has _LOW_ entropy.
* The molecules in water have more positions to move around, so water in liquid state has _MEDIUM_ entropy.
* The molecules inside water vapor can pretty much go anywhere they want, so water vapor has _HIGH_ entropy.
![0_lwoapnwcaw27e5cv_](https://user-images.githubusercontent.com/13907836/46784275-4a897e00-cce2-11e8-8fe5-b29aa6e38422.png)

# Entropy and Knowledge
Let's start with an example.Let’s say we have 3 buckets with 4 balls each. The balls have the following colors:
1. Bucket 1: 4 red balls 
2. Bucket 2: 3 red balls, and 1 blue ball
3. Bucket 3: 2 red balls, and 2 blue balls
![1__epn0wclzjs4cypi1cmiwq](https://user-images.githubusercontent.com/13907836/46784463-09459e00-cce3-11e8-938c-cd8e82d9ca5e.png)

What information do have from the 3 buckets?
* In Bucket 1, we know with 100% **certainty** that the ball is red.
* In Bucket 2, we know with 75% **certainty** that the ball is red, and with 25% **certainty** that it’s blue.
* In Bucket 3, we know with 50% **certainty** that the ball is red, and with 50% **certainty** that it’s blue.

So it makes sense to say that Bucket 1 gives us the most amount of **knowledge** about what ball we’ll draw (because we know for sure it’s red),that Bucket 2 gives us some **knowledge**, and that Bucket 3 will give us the least amount of **knowledge**. So we say that Bucket 1 has the _least amount of entropy_, Bucket 2 has _medium entropy_, and Bucket 3 has _the greatest amount of entropy_.
![0_kvgucliyuvud7q6n_](https://user-images.githubusercontent.com/13907836/46784733-16af5800-cce4-11e8-8bcb-c59d31f56bc7.png)

# Entropy and Probability
## Math Background
How do you know when to use multiplication and when to use addition in probability? 

If you want the probability of A **AND** B you multiply. If you want the probability of A **OR** B you add.Example :

The chance of heads this flip followed by tails next flip is P(heads) * P(tails) = (1/2) ⋅ (1/2) = 1/4 = 25% ; the chance of either heads or tails this flip is P(heads) + P(tails) = (1/2) + (1/2) = 1 = 100%.

**Binary Numbers**

remember binary numbers are base-2 Numbers. 

**Log Function**

![hbv](https://user-images.githubusercontent.com/13907836/46786445-b9b6a080-cce9-11e8-947a-1fe8a8f982fd.PNG)
![uyf](https://user-images.githubusercontent.com/13907836/46786446-b9b6a080-cce9-11e8-81a0-7f2a31fc99ed.PNG)

![capture](https://user-images.githubusercontent.com/13907836/46785135-b5888400-cce5-11e8-88f6-a5e8fa70ce99.PNG)
![easwe](https://user-images.githubusercontent.com/13907836/46786905-24b4a700-cceb-11e8-889f-eafc558f34b9.PNG)

## Back to Example
So now the question is, how do we come up a formula which gives us a low entropy number for a bucket with 4 red balls, a high entropy number for a bucket with 2 red and 2 blue balls, and a medium entropy number for a bucket with 3 red and 1 blue balls?

Well, as a first attempt, let’s remember the definition of entropy:(back to the water molecule example) If molecules have many possible rearrangements, then the system has high entropy, and if they have very few rearrangements, then the system has low entropy. So a first attempt would be to count the number of rearrangements of these balls. In this case, we have 1 possible rearrangement for Bucket 1, 4 for Bucket 2, and 6 for Bucket 3.
![1_c06nx9nwnjxyafxmppnmnq](https://user-images.githubusercontent.com/13907836/46785517-d1405a00-cce6-11e8-9fb7-7eef1fb2e45d.png)
![0_kvgucliyuvud7q6n_](https://user-images.githubusercontent.com/13907836/46785540-e2896680-cce6-11e8-83a3-cb6eefa61028.png)

This number of arrangements won’t be part of the formula for entropy, but it gives us an idea, that if there are many arrangements, then entropy is large, and if there are very few arrangements, then entropy is low. The idea is, to consider the probability of drawing the balls in a certain way, from each bucket.

# Entropy Formula
So, in order to come up with a formula, we’ll consider the following game for the buckets of balls.

The rules go as follows:
1. We choose one of the three buckets.
2. We are shown the balls in the bucket, in some order. Then, the balls go back in the bucket.
3. We then pick one ball out of the bucket, one at a time, record the color, and return the ball back to the bucket.
4. If the colors recorded make the same sequence than the sequence of balls that we were shown at the beginning, then you win. If not, then you lose.

This may sound complicated, but it’s actually very simple. Let’s say for example that we’ve picked Bucket 2, which has 3 red balls, and 1 blue ball. We’re shown the balls in the bucket in some order, so let’s say, they’re shown to us in that precise order, red, red, red, blue. Now, let’s try to draw the balls to get that sequence, **red, red, red, blue**. What’s the probability of this happening? Well…

1. In order for the first ball to be red, the probability is 3/4, or 0.75 or 75%.
2. For the second ball to be red, the probability is again 3/4. (Remember that we put the first ball back in the bucket after looking at its color.)
3. For the third ball to be red, the probability is again 3/4.
4. For the fourth ball to be blue, the probability is now 1/4, or 0.25 or 25%.

So we can conclude that the probability of the 4 of them to happen, is (3/4) * (3/4) * (3/4) * (1/4) = 27/256, or 0.105 04 10.5%. In the figures below, we can see the probabilities of winning if we pick each of the three buckets.
![1_1pwuh5vz4762kntrua486g](https://user-images.githubusercontent.com/13907836/46785939-292b9080-cce8-11e8-8eba-154218a93d96.png)
![1_c4vctzxvp5zlwk9gcblnsg](https://user-images.githubusercontent.com/13907836/46785952-39437000-cce8-11e8-861e-375db85f5c39.png)
![1_gznfthcifql4llybfvzhmg](https://user-images.githubusercontent.com/13907836/46785973-4ceed680-cce8-11e8-9a1d-38a88fd216a0.png)
![1_dsw-c4p43jqynfxwoytxow](https://user-images.githubusercontent.com/13907836/46786001-62640080-cce8-11e8-9ab8-095496533bd0.png)

The following is a very simple trick, yet used very widely, particularly in Machine Learning. See, **products** are never very good. Here we have a product of 4 numbers, which is not bad, but imagine if we had a million data points. How would the product of a million small probabilities (between 0 and 1) would look? It would be a ridiculously tiny number. In **general we want to avoid products** as much as we can. What’s better than a product? Well, a **sum**! And how do we turn products into sums? Exactly, using the **logarithm function**, since the following identity will be very helpful:

![0_v6hxtslvczuibani_](https://user-images.githubusercontent.com/13907836/46786182-f930bd00-cce8-11e8-877a-d617c4c83370.png)

So, what do we do? Well, we have a product of four things, we take the logarithm, and that becomes the sum of four things.
In the case of Bucket 2 (3 red balls, 1 blue ball), we have the following:

![fthr](https://user-images.githubusercontent.com/13907836/46786668-68f37780-ccea-11e8-88bf-d891c0f12adc.PNG)
![adsrg](https://user-images.githubusercontent.com/13907836/46786739-99d3ac80-ccea-11e8-8708-bf221644db63.PNG)

(For purposes of this post, we’ll take logarithm base 2, we’ll see later why (Hint: Information theory))

Multiply by -1, to make things positive because as you can see the inverse of log is just -log. so now we have 3.25

Now, as a final step, we take the average, in order to normalize. And that’s it, that’s the entropy! For Bucket 2, it’s 0.811:
![sd](https://user-images.githubusercontent.com/13907836/46787041-807f3000-cceb-11e8-93fd-beb2c7984df5.PNG)
![asdf](https://user-images.githubusercontent.com/13907836/46787168-c3410800-cceb-11e8-9736-7979c7fb4769.PNG)
![45wfd](https://user-images.githubusercontent.com/13907836/46787169-c3410800-cceb-11e8-8ed1-cf39744be78e.PNG)

So we have our formula for entropy, the negative logarithm of the probability of winning at our game. Notice that this is low for Bucket 1, high for Bucket 3, and medium for Bucket 2. In summary, we have the following:
![wewew](https://user-images.githubusercontent.com/13907836/46787217-e5d32100-cceb-11e8-8628-fb3834c01cc4.PNG)
