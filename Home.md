# How to add Verifier in your CatWeb website
This wiki will be talking about how to add Verifier in your CatWeb website

# Follow these steps:

## Step 1 - Get the code
Get the Verifier code in https://raw.githubusercontent.com/V31nc/Verifier/refs/heads/CatWeb/Code

## Step 2 - Import

Import and paste the code in your website

![image](https://github.com/user-attachments/assets/950b1bb7-774d-419e-899e-62d264debf78)

## Step 3 - Check for tags

Check for the script by going to `Page/Verifier/Contents/Script` to make Verifier work properly

![image](https://github.com/user-attachments/assets/b856c513-d4ed-4953-bdbd-ae45cd975a6e)

### This is what the script should looked like:

![image](https://github.com/user-attachments/assets/14648c0f-2225-480e-b665-4e54412784ca)

<pre>
Make UI visible

Parent Verifier API Link to 2Box

Make Verifier API Link visible
</pre>


<pre>
Get query string parameter generatecode → code

Get query string parameter website → website

If {code} is equal to true

Set r to random 100000 999999

Set variable a to api.verifier

Set variable b to .rbx?authorize=true

Set variable c to &code=l{r}

Set variable d to &targetsite=

Broadcast code:l{r} across page

Redirect to {a}{b}{c}{d}{website)
</pre>

### Step 30 - Generate a API Link

In your CatWeb browser, go to `verifier.rbx/API_Link_Generator`

![image](https://github.com/user-attachments/assets/7e569380-b90c-4e22-8b25-53177ed76af8)
