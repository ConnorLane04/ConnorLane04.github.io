---
layout: post
title:  "Ultraprimes and BSD part 1"
date:   2026-12-30 00:00:00 -0400
categories: Galois-Cohomology
---

Iwasawa theory has recently seen an invention coming from a somewhat unexpected source: model theory. The concept goes by the name *ultraprime*, and they were first introduced in a 2021 paper of Sweeting [Swe21], inspired by ideas of Scholze [Sch18]. At first, all they did was simplify certain arguments, though since then they have been used by Loeffler-Zerbes [LZ25] and Angurel [Ang27] to overcome technical issues. 

Discussing these technical improvements is not really fit for a blog post with a target audience of "general number theorist", so instead I want to use them to present a streamlined proof of analytic rank 0 BSD.[^1] In particular, we will prove the following

**Theorem:** Let $E/\mathbb{Q}$ be an elliptic curve with analytic rank $0$. Then $E$ has rank $0$, and for all but finitely many primes $p$, (specifically, the primes where the $p$-adic Tate module of $E$ is not surjective, and also $2$ and $3$), the group $Ш(\mathbb{Q},E)[p^\infty]$ is has trivial divisible part.

This theorem was certainly known before ultraprimes, however it involved a fairly convoluted argument that required a really intricate knowledge of the groups $H^1(\mathbb{Q},E[p^n])$ as $n$ varied. Notably, these groups are at best $\mathbb{Z}/p^n\mathbb{Z}$-modules. We'll work exclusively with cohomology groups that are vector spaces. This will heavily simplify the argument.

However, to give this argument, I first want to explain what an ultraprime is, so that's what this blog post is all about. We'll start with ultrafilters, use them to define ultraprimes, and finally discuss Galois cohomology with ultraprimes.

The coming sequels are likely going to be a pt. 2 on Selmer groups and a pt. 3 on the actual proof of BSD.

# Ultrafilters

**Definition**: An ultrafilter $\mathcal{U}$ is a subset of the powerset of $\mathbb{N}$ such that

 0. $\mathbb{N}\in \mathcal{U}$
 1. If $S\in \mathcal{U}$ and $S\subseteq T$, then $T\in \mathcal{U}$.
 2. If $S,T\in \mathcal{U}$, then $S\cap T\in \mathcal{U}$.
 3. For any $S\subseteq \mathbb{N}$, exactly one of $S$ and $\mathbb{N}\setminus S$ is in $\mathcal{U}$.

Intuitively, you should think of an ultrafilter as being a list of "big" subsets of $\mathbb{N}$. Another definition, which may make this perspective more transparent, is that its a measure on $\mathbb{N}$ that takes values in $$\{0,1\}$$, except it only needs to be finitely additive instead of countably additive. Because of this, we say that something indexed by natural numbers happens $\mathcal{U}$-almost-always if it happens for a subset of $\mathbb{N}$ thats in $\mathcal{U}$. We also sometimes call sets in $\mathcal{U}$ "$\mathcal{U}$-big" and sets outside of $\mathcal{U}$ "$\mathcal{U}$-small"

**Example**: choose $a\in \mathbb{N}$. Then there is an ultrafilter $\mathcal{U}_a$, called the principal ultrafilter for $a$, given by

$$\mathcal{U}_a=\{S\subseteq \mathbb{N}|a\in S\}.$$

principal ultrafilters are nice[^2], but they're also kind of boring. So the natural question is whether there are other ultrafilters. This is a surprisingly subtle question, but the answer is yes as long as you allow for the axiom of choice. The following theorem is far from the most you can say, but it is good enough for us

**Proposition**: There exists a nonprincipal ultrafilter $\mathcal{U}$. It contains every cofinite subset of $\mathbb{N}$.

**Proof** (sketch): We use Zorn's lemma. You can consider the poset of all subsets of $\mathbb{N}$ that satisfy conditions (2) and (3) in the definition of ultrafilter and also contain every cofinite subset. You prove it satisfies the conditions of Zorn's lemma (this isn't so bad: its nonempty because the set of all cofinite subsets is in it, and we have upper bounds for all chains by taking unions.) You can also show that any maximal element is an ultrafilter. $\square$

From now on, every ultrafilter we work with will be a nonprincipal ultrafilter.

## Ultraproducts

Ultrafilters allow us to make quite a general construction called an ultraproduct. Say we have an countably infinite family of sets $S_0,S_1,\dots$. Then their ultraproduct is written

$$\prod_{i=0}^\infty S_i /\mathcal{U}$$

This is a quotient of $\prod_{i=0}^\infty S_i$ by the equivalence relation that $(s_0,s_1,\dots)\sim_{\mathcal{U}}(t_0,t_1,\dots)$ if the set $$\{i:s_i=t_i\}$$ is in $\mathcal{U}$.

We give some examples of how ultraproducts behave. All of these are special cases of Łoś's theorem, but we won't need it's full statement for where we're going.

**Example 1:** If every set $S_i$ is the same *finite* set, say $S_i=S$, then $\prod S_i/\mathcal{U}=S$.

*Proof.* We define a map $\varphi: \prod S_i/\mathcal{U} \to S$ as follows. Suppose $$S=\{a_1,\dots a_n\}$$, and let $s=(s_0,s_1,\dots)\in \prod S_i/\mathcal{U}$. Define $$X_j=\{i:s_i=a_j\}$$. Then the $X_j$ are disjoint and $\bigcup_{j=1}^n X_j=\mathbb{N}$. It follows by the ultrafilter property that exactly one of the $X_j$s are in $\mathcal{U}$: if two of them were in $\mathcal{U}$, then their intersection $\varnothing$ would be in $\mathcal{U}$, which is not allowed. If none of them were in $\mathcal{U}$, then their *finite* union $\mathbb{N}$ would not be in $\mathcal{U}$, which is also not allowed. Say $X_m\in \mathcal{U}$. Then we set $\varphi(s)=a_m$. We can check that the inverse to this map is the diagonal $a_j \mapsto (a_j,a_j,\dots)$, so $\varphi$ is a bijection. $\square$

**Example 2:** If $G_i$ is a family of groups, then $\prod G_i/\mathcal{U}$ is a group.

*Proof.* We know that their regular product $\prod G_i$ is a group, so it suffices to check that the set $$[1]_{\mathcal{U}}=\{g=(g_0,g_1,\dots)\in \prod G_i:g\sim_{\mathcal{U}} (1,1,\dots) \}$$ is a normal subgroup. By definition, $[1]$ is the set of elements $(g_0,g_1,\dots)$ of $\prod G_i$ such that $g_i=1$ $\mathcal{U}$-almost-always. Clearly $1\in [1]$, and if we have $g,h\in [1]$, then $g_i=1$ $\mathcal{U}$-almost-always and $h_i=1$ $\mathcal{U}$-almost always, so the intersection of these sets, $$\{i:g_i=h_i=1\}$$ is also in $\mathcal{U}$. The set $$\{i:g_ih_i=1\}$$ contains this set, so therefore is also in $\mathcal{U}$, and therefore is in $\mathcal{U}$, so $gh\in [1]$. We leave checking normality as an exercise. $\square$

**Example 3:** If $S_i$ and $T_i$ are collections of sets and $S_i=T_i$ $\mathcal{U}$-almost-always, then $\prod S_i/\mathcal{U}=\prod T_i/\mathcal{U}$.

*Proof.* For each $j$ such that $S_j\neq T_j$, fix $t_j^\ast\in T_j$. Then define $\varphi:\prod S_i/\mathcal{U}\to \prod T_i/\mathcal{U}$ by

$$\varphi(s_0,s_1,\dots)=\left(\begin{cases}s_i & S_i=T_i \\ t_i^\ast & S_i\neq T_i \end{cases}\right)_{i\in \mathbb{N}}$$

and one defines an inverse $\varphi^{-1}$ similarly by choosing $s_j^\ast \in S_j$ when $T_j\neq S_j$. One checks that these are inverses as the $i$th index of $\varphi^{-1}(\varphi(s))$ is equal to the $i$th index of $s$ as long as $S_i=T_i$, which is true $\mathcal{U}$-almost-always, so these elements are equivalent under $\sim_{\mathcal{U}}$. $\square$

Example $3$ is very powerful, as it lets us modify any ultraproduct at a finite (or more generally, at a $\mathcal{U}$-small) set of entries, while keeping the resulting ultraproduct the same. For example:

**Example 4:** The ultraproduct of $\mathbb{F}_\ell$ for all primes $\ell$ is a characteristic $0$ field.

*Proof.* First we need to check that this is a field, but this follows by methods similar to example (2). To see that it is characteristic $0$, we want to show that for any prime $p$ and any $x\in \prod \mathbb{F}_p/\mathcal{U}$ we have $px=0$ implies $x=0$. We use example $3$ to replace $\mathbb{F}_p$ in the ultraproduct with any other field, let's just say $\mathbb{Q}$. Then let $x=(x_0,x_1,\cdots)$ with $px=0$. Then $px_i=0$ for $\mathcal{U}$-almost-all $i$, and since none of the fields in the ultraproduct are characteristic $p$, we have $x_i=0$ for $\mathcal{U}$-almost-all $i$, so $x=0$. This completes the proof. $\square$

Incidentally, this example also shows a property that isn't preserved by ultraproducts. Even though all of the fields $\mathbb{F}_p$ are finite, their ultraproduct was characteristic $0$, and therefore infinite. In general, an ultraproduct of finite sets of bounded size will be finite, whereas an ultraproduct of finite sets of unbounded size might be infinite.

# Ultraprimes

Now that we have background on ultraproducts, we can demonstrate their application to number theory. For a number field $K$, let $V_K$ denote the set of places of $K$, and define the set of ultraprimes

$$M_K:= \prod V_K/\mathcal{U}.$$

There are two types of ultraprimes: constant ultraprimes and nonconstant ultraprimes. Constant ultraprimes are primes in the image of the diagonal embedding $V_K \to M_K$. So if $p$ is a prime, then $\mathsf{p}=(p,p,p,p,p,\dots)$ is an ultraprime. More interesting are the nonconstant ultraprimes. For example, $\mathsf{q}=(2,3,5,7,\dots)$ cannot be in the image of the diagonal embedding, because $\mathsf{q}$ only agrees with a constant ultraprime in one entry, and finite sets are never $\mathcal{U}$-big. The constant ultraprimes should be thought of as a copy of $V_K$ in $M_K$, whereas the nonconstant ultraprimes are the new stuff.

We can say an ultraprime $\mathsf{q}=(q_0,q_1,\dots)$ is Archimedean if $q_i$ is Archimedean for $\mathcal{U}$-almost-every $i$. And we can actually prove that all Archimedean ultraprimes are constant ultraprimes. If $v_1,\dots,v_{r+s}$ is the set of all Archimedean primes of $K$, then if an ultraprime is archimedean we can define sets $$X_j=\{i\in \mathbb{N}:q_i=v_j\}$$. Then $\bigcup X_j\in \mathcal{U}$, so some $X_j\in \mathcal{U}$, say $X_m$, and therefore $\mathsf{q}\sim_{\mathcal{U}}(v_m,v_m,\dots)$.

Another basic definition we can give is the residue field of an ultraprime. Say $\mathsf{q}$ is a nonarchimedean ultraprime. Then the set of $i$ with $q_i$ Archimedean is finite, so it is equivalent to a sequence $(\tilde{q}_0,\tilde{q}_1,\dots)$ containing no Archimedean primes, so we'll just assume $q_i$ is such a sequence. Then define 
$$\mathbb{F}_{\mathsf q}=\prod \mathbb{F}_{q_i}/\mathcal{U}.$$
By example $3$, the choice of how to modify the original sequence $(q_i)$ does not effect the resulting ultraproduct, so this is well defined. By an argument similar to example $4$, this is a characteristic $0$ field whenever $\mathsf{q}$ is a nonconstant ultraprime.

One can go further in this direction, defining the $\mathsf{q}$-adics, and construct a "classical algebraic number theory" of ultraprimes, but somehow more important is the Galois theory of ultraprimes

## The Frobenius element of an ultraprime

If $\mathsf{q}$ is a *nonconstant* ultraprime, we can define a conjugacy class $\[\text{Frob}\_{\mathsf{q}}\]\subseteq G_{\mathbb{Q}}$ of Frobenius elements for $\mathsf{q}$. Let me point out that this is slightly more weird than it looks: regular primes $p$ do *not* have Frobenius conjugacy classes in $G_{\mathbb{Q}}$ because of ramification! If $L/K$ is a Galois field extension, then $\[\text{Frob}_{p}\]\subseteq \text{Gal}(L/K)$ only exists if $L/K$ is unramified at $p$. So part of what I am claiming is that every extension of number fields is unramified at all nonconstant ultraprimes.

Why should you believe this? Let $L/K$ be an extension of number fields and let $\mathsf{q}$ be an ultraprime. There's a finite set $\Sigma$ of classical primes of $K$ ramified in $L/K$, so let's say $\mathsf{q}$ is ramified in $L/K$ if $q_i\in \Sigma$ for $\mathcal{U}$ almost every $i$. Then $\Sigma$ is a finite set, so we can do the same trick as we did for Archimedean ultraprimes: there will be some $p\in \Sigma$ such that $q_i=p$ $\mathcal{U}$-almost-always, which means $\mathsf{q}=p$, so $\mathsf{q}$ is constant.

Before we define the Frobenius element of an ultraprime, we need some facts about how conjugacy classes behave under projections. If $\varphi: G\to H$ is a surjective map of groups and $[c]$ is a conjugacy class in $G$, then $\varphi([c])$ is a conjugacy class of $H$. Also, if $G=\varprojlim G_i$ and we have conjugacy classes $[c]_i$ in $G_i$ stable under projections, then $\varprojlim [c]_i$ defines a conjugacy class in $[c]$. 

Now let's actually define $\[\text{Frob}\_{\mathsf q}\]$ for a nonconstant ultraprime $\mathsf{q}$. We fix a series of finite Galois extensions $K\subseteq K_1 \subseteq K_2 \subseteq \cdots$ with $\bigcup K_j=\overline{K}$. For each $j$, we can modify the list $q_i$ to not contain any primes ramified in $K_j/K$ while keeping the ultraprime the same. Then since there are finitely many conjugacy classes in $\text{Gal}(K_j/K)$, so there is some conjugacy class $[c]\in \text{Gal}(K_j/K)$ such that $\[\text{Frob}\_{q_i}\]=[c]$ $\mathcal{U}$-almost-always. We use this to define $\[\text{Frob}_{\mathsf q}\]_j\subseteq \text{Gal}(K_j/K)$. Taking the inverse limit of these classes gives a conjugacy class in $G_K$, that we can show is independent of all our choices, and we call this the frobenius conjugacy class of $\mathsf q$. 

**Proposition**: Let $[c]$ be a conjugacy class in $G_K$. Then there is an ultraprime $\mathsf{q}$ with $$[\text{Frob}_{\mathsf q}]=[c]$$.

*Proof.* Fix a sequence of fields $K=K_0 \subseteq K_1 \subseteq K_2\subseteq \cdots$ as in the definition of the frobenius element of an ultraprime. Let $[c]\_j$ be the projection of $[c]$ to $\text{Gal}(K_j/K)$. For each $j$, use the Chebotarev density theorem to find a prime $q_i$ of $K$ with $\[\text{Frob}\_{q_i}\]\_i=[c]\_i$. If $j\leq i$, then by the projection compatibility of frobenius elements we also have $\[\text{Frob}\_{q_i}\]\_j=[c]\_j$. This sequence gives an ultraprime $\mathsf{q}=(q_0,q_1,\dots)$. For each $j$, $\[\text{Frob}\_{q_i}\]\_j=[c]\_j$ for all $i\geq j$, so it is true $\mathcal{U}$-almost always, so $\[\text{Frob}\_{\mathsf q}\]\_j=[c]\_j$ and therefore $[\text{Frob}_{\mathsf q}]=[c]$. $\square$

It is worth spending a moment to ruminate on this result because it is, in my opinion, the point of ultraprimes. If we want to get a prime with a specific frobenius, then our best tool is the Chebotarev density theorem, which says that any conjugacy class in any finite quotient of $G_K$ has a prime with that Frobenius. But the result we get with ultraprimes is an improvement on this because we no longer have to take finite quotients. This sort of allows primes to do whatever we want.

**Definition**: If $\mathsf{q}$ is a nonconstant ultraprime, we define the value of $\mathsf q$ under the cyclotomic character to be the image of $\[\text{Frob}\_{\mathsf q}\]$ under the maps $G_{\mathbb{Q}}\to \text{Gal}(\mathbb{Q}^{\text{ab}}/\mathbb{Q})\cong \hat{\mathbb{Z}}^\times$. (Since $\hat{\mathbb{Z}}^\times$ is an abelian group, the conjugacy class becomes a single element.)

**Definition**: Let $\mathsf{q}$ be a nonconstant ultraprime. We define its local Galois group $G_{K_\mathsf{q}}$ to be $\hat{\mathbb{Z}}\ltimes \hat{\mathbb{Z}}(1)$. The first $\hat{\mathbb{Z}}$ is generated by Frobenius, and is isomorphic to $G_{\mathbb{F}\_{\mathsf q}}$, and it acts on the inertia subgroup $I_{\mathsf q}=\hat{\mathbb{Z}}(1)$ via the cyclotomic character.

Here there is an important difference between classical primes and nonconstant ultraprimes. Usually, primes have a decomposition group $G_p\subseteq G_{\mathbb{Q}}$ and a local Galois group $G_{\mathbb{Q}\_p}$, and these are isomorphic. For ultraprimes, while we do have a map $G_{K_{\mathsf{q}}}\to G_{K}$, this map is not injective! The entire inertia subgroup is in the kernel, and the quotient $G_{K_{\mathsf q}}/I_{\mathsf q}$ is sent to the subgroup of $G_K$ generated by a Frobenius element of $\mathsf{q}$. 

# Galois cohomology of ultraprimes

After explaining the Galois theory of ultraprimes, we need to explain how to do Galois cohomology with ultraprimes. First we explain local Galois cohomology for an ultraprime. Let $M$ be a finite $G_K$ module and $\mathsf{q}$ be an ultraprime. Then $M$ is a $G_{K_{\mathsf q}}$-module via the map $G_{K_{\mathsf q}}\to G_K$, so we can consider the local Galois cohomology groups

$$H^n(G_{K_{\mathsf q}},M).$$

Alternatively, if $\mathsf{q}=(q_0,q_1,q_2,\dots)$, we can consider the ultraproduct

$$\prod H^n(G_{K_{q_i}},M)/\mathcal{U}.$$

Both of these are reasonable candidate definitions for $H^n(K_{\mathsf q},M)$, and it was proven by Naomi Sweeting that they are equivalent. If $T$ is pro-$p$ and we want continuous cohomology, then the first definition still works, but for the second we have to use an inverse limit

$$H^n_{\text{cts}}(K_{\mathsf q},T):= \varprojlim_j \prod_i H^n(G_{K_{q_i}},(T/p^j)^{G_{K_{S_i}}})/\mathcal{U}.$$

Finally, if we want continuous cohomology for $V=T\otimes \mathbb{Q}_p$, then once again the second definition works unchanged, and if we want to use the first definition then we have

$$H^n_{\text{cts}}(K_{\mathsf q},V):= \mathbb{Q}_p\otimes \varprojlim_j \left(\prod_i H^n(G_{K_{q_i}},(T/p^j)^{G_{K_{S_i}}})/\mathcal{U}\right).$$

This gives us a good definition of local cohomology for an ultraprime, but what about global cohomology with respect to ultraprimes? If $M$ is a finite Galois module, $\mathsf{S}\subseteq M_K$ is a finite set of ultraprimes, can we define $H^i_{\mathsf{S}}(K_S,M)$? 

This is a slightly more subtle situation than the local cohomology. We'll write $\mathsf{S}=(S_0,S_1,\dots)$ where the $S_i$ are each sets of finite primes. Let $K_{S_i}$ be the maximal extension of $K$ unramified outside of $S_i$. Then we can define

$$H^n(K_{\mathsf{S}}/K,M):=\prod H^n(K_{S_i}/K,M^{G_{K_{S_i}}})/\mathcal{U}.$$

This is an analogue of the second definition for local ultraprime cohomology. The analogue of the first definition is much more subtle as we don't have a definition for $\text{Gal}(K_{\mathsf{s}}/K)$, however recent work of Angurel should allow us to do this. Roughly speaking, one should think of the group $G_K$ as the Galois group of the maximal extension of $K$ unramified outside all ultraprimes, so unlike restricting ramification with classical primes, we won't be doing Galois cohomology with a quotient of $G_K$. You can think of this a reflection of the fact that the maps $G_{\mathsf q}\to G_K$ are only injective for constant ultraprimes. However, despite all these complications, it still can be done.[^3]

Either way, we can make do with the ultraproduct definition. As we did with local cohomology, if $T$ is a finitely generated $\mathbb{Z}_p$-module and $V=T\otimes \mathbb{Q}_p$, then we define

$$H^n_{\text{cts}}(K_{\mathsf{S}}/K,V):=\mathbb{Q}_p \otimes \varprojlim_j\left(\prod_i H^n(K_{S_i}/K,(T/p^j)^{G_{K_{S_i}}})/\mathcal{U}\right).$$

If $(q_i)=\mathsf{q}$ is an ultraprime and $\mathsf{S}=(S_i)$ is a finite set of ultraprimes, we have an iocalization map $H^n(K_{S_i}/K,M^{G_{K_{S_i}}})\to H^i(K_{q_i},M)$. Since the ultraproduct is functorial, we get a map $H^n(K_{\mathsf{S}}/K,M)\to H^n(K_{\mathsf{q}},M)$. Taking an inverse limit of these gives us a map on $\mathbb{Z}_p$ modules for continuous cohomology, and tensoring with $\mathbb{Q}_p$ gives us one for $\mathbb{Q}_p$ vector spaces.

## The upshot of it all

That was a lot of yapping, but what will we need to do our proof of BSD? Not much. We just need: 

- If $\mathsf{q}$ is an ultraprime and $V$ is a Galois representation, there is a group $$H^1_{\text{cts}}(K_{\mathsf {q}},V)$$. It can be computed using group cohomology for $G_{\mathsf{q}}$, acting on $V$ via the map $G_{\mathsf{q}}\to G_K\to \text{Aut}(V)$.
- If $\mathsf{S}$ a set of ultraprimes and $V$ is a Galois representation, there is a group $$H^1_{\text{cts}}(K_{\mathsf{S}}/K,V)$$.
- There is a localization map $$H^1_{\text{cts}}(K_{\mathsf{S}}/K,V)\to H^1_{\text{cts}} (K_{\mathsf{q}},V)$$
- All of these constructions agree with classical constructions when $\mathsf{q}$ is a constant ultraprime.

The resulting theory of ultraprime cohomology is as simple as, if not simpler than, regular primes. All of these groups act basically the same as their finite prime counterparts, with the simplification that nonconstant ultraprimes act as if they have residue characteristic $0$. So there's no wild ramification to worry about there! Moreover, there are way more ultraprimes than there are classical primes. This makes this machinery extremely useful for cases where we need to find primes with controlled behavior, which is exactly the way we will use them in our proof of BSD.

- [Ang27] this isn't actually online yet but he explained it at a conference. He said he has plans to post a preprint soon
- [LZ26] Loeffler, David and Zerbes, Sarah. "Ultra-Kolyvagin systems and non-ordinary Selmer groups". (2025)
- [Sch18] Scholze, Peter. "On the p-adic cohomology of the Lubin-Tate tower" Ann. Sci. Ec. Norm. Super. (2018)
- [Swe21] Sweeting, Naomi. "Kolyvagin’s conjecture and higher congruences of modular forms”. (2021)

[^1]: you can tell I didn't use AI to write this because they won't let you ask about elliptic curves

[^2]: or maybe not. Some say they cause dictatorships

[^3]: What cannot be done, it seems, is prove the definitions are equivalent. They agree for $H^1$, but for $H^2$ they differ, and I don't know which one is correct. Luckily, we only care about $H^1$ for where we're going, so its fine right now. However further developments in ultraprimes will need to answer this question, as certain tools in Iwasawa theory like Selmer complexes do require us to have good definitions for $H^2$.
