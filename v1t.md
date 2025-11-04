# v1tCTF writeups

![alt text](./images/result.png)

## Index / Table of contents

- [v1tCTF writeups](#v1tctf-writeups)
- [Web](#web-challs)
  - [Login panel](#login-panel)
  - [Stylish Flag](#stylish-flag)
  - [Mark the lyrics](#mark-the-lyrics)  
  - [Tiny Flag](#tiny-flag)
  - [5571](#5571)
- [Osint](#osint)
  - [Amongus](#amongus)
  - [Duck company](#duck-company)
  - [16th_Duck]( #16_Duck)
  - [Dusk till Duck](#dusk-till-duck)  
  - [The Forgotten Inventory](#The-Forgotten-Inventory)
- [Reverse Engineering](#reverse-engineering)
  - [Python Obf](#py-obf)
  - [Duck RPG](#Duck-RPG)
- [Crypto](#crypto)
  - [modulo Mystery](#modulo)
  - [random stuff](#random-stuff)
  - [shamir's secret](#shmairs-secret)
  - [whitespace](#whitspace)
  - [Misconfigured RSA](#misconfig_rsa)
  - [Lost Some Binary](#Lost-Some-Binary)

- [Misc](#misc)
  - [Talking Duck](#Talking_Duck)
  - [emoji thief](#emoji-message)
  - [blank](#blank)
  - [RotBrain](#RotBrain)
  - [Polyglot](#Polyglot)
  - [Specimen 512](#Specimen-512)





  # Web Challenges

  ## Login Panel
   - Used inspect website source
   - In login source code, found out that username and password were present there in SHA256Hex encoding
   - decoded username and password and found the flag
  ### Flag:
     v1t{p4ssw0rd}


  ## Stylish Flag
   - In the html code of the website found out that some of the text was hidden by making the opacity 0.05
   - made the opacity=1 and the flag was 180 degree rotated , so made the rotation 0 degree and found the flag
  ### Flag:
    v1t{H1D30UT_CSS}

  ## Tiny Flag
    - went to the developers tool and went into the network tab
    - found favicon in the network tab previewed it and found the flag
  ### Flag:
    V1T{T1NY_ICO}
  
  ## 5571
    - got to know that in this ssti challenge i had to encode every command and then send it
    - gave many commands then finally got the flag on a command
  ### Flag:
    v1t{n0th1ng_b34ts_url_ssti_9cfac8e6b8978e3f6037d9608fed7767}

  ## Mark The Lyrics
    - looked at the html code of the website and noticed the mark elements inside which was the flag after combining
  ### Flag:
     v1t{MCK-pap-cool-ooh-yeah}
    



# Osint

  ## Amongus
  ![alt text](./images/amongus.png)
   - searched the image with google lens and found out it was ho chi minh city University of Information Technology so the flag was v1t{UIT}

 ### Flag:
    v1t{UIT}
 
  ## Duck Company
  ![alt text](./images/duck_company.png)
  - Reverse search the image , leads to the website selling the product and website name is the flag.
  ### Flag:
    v1t{dcuk_com}

  ## 16th Duck
  ![alt text](./images/place.png)  ![alt text](./images/belonging.png)
  - searched the medals on google lens and found a website selling the same medals found out they were from russian fsb unit.
  - searched for russian fsb units found a pdf giving all russian fsb bases and their coordinates checked the satelite image of the unit given and found the exact one.
  - the coordinates of the image was the flag

  ### Flag:
     v1t{55.592169,37.689097}

  ## Dusk Till Duck 
  ![alt text](./images/dusk_till_duck.jpg)
  - used google lens and found the exact image on istock
  - the image was taken on thames river thought it was UK but later found out the mentioned river is in Canada
  - traced the thames river in Canada on google maps and tried all the parks on its banks and found the flag , the park was Ivey park.
  ### Flag:
      v1t{Ivey_Park}

  ## The forgotten Inventory
  - googled "CSV" "military equipment" "2007" "Operation Iraqi Freedom" and found a mail on wikileaks website
  - the mail was from Davids J Hoskins
  ### Flag:
     v1t{david.j.hoskins@us.army.mil}





# Rev

  ## Python 0bf
  - deobfuscated the .py file given and found the flag
  ### Flag:
    v1t{d4ng_u_kn0w_pyth0n_d3bugg}

  ## Duck RPG
  - there were 2 files one contained game and another contained result
  - after finishing the game the result wasn't opening
  - looked at the code of both the files found out that result file contained the flag directly but had translate the language to english
  ### Flag:
    v1t{p4tch_th3_b4tch_t0_g3t_th3_s3cr3t_3nd1ng}

  


# Crypto
  
  ## Lost Some Bianry
  - decoded the file of binary given and got a message
  - it said something about LSB and gave 12 number in bracket
  - Applied LSB steganography to get the final flag
  ### Flag:
    v1t{LSB:>}

  
  ## Modulo Mystery
  - In the modulo.py file each character is encrypted according to the random key generated between 1-100
  - wrote a code to find the flag by decrypting the characters since first three letters of the flag are v1t used that to find the decryption method
  ### Flag:
    v1t{m0dul0_pr1z3}

  
  ## Misconfigured RSA
  - n,e,c values were give, so executed a python code to decrypt the flag
  ### Flag:
    v1t{f3rm4t_l1ttl3_duck}



  ## Whitespace
  - found out the txt file given was not actually empty there were spaces so i found an online whitespace decoder and found the flag
  ### Flag:
    v1t{1_c4nt_s33_4nyth1ng}



  ## Shamir's Duck
  - the file in this challenge contained 6 people's names and hex values assigned to each one of them
  - since it was given in the question that flag can be found by combining message from three people
  - wrote a python code which interpolated 3 shares consecutively and found which 3 shares form the flag then printed the flag
  ### Flag:
    v1t{555_s3cr3t_sh4r1ng} 


  ## Random Stuff
  - There were 2 parts of python file part one had a RSA type code
  - part two had a decrypter
  - after combining those 2 codes and executing them, found the flag
  ### Flag:
    v1t{Pseud0_R4nd0m_G3ner4t0r_1s_n0t_th4t_h4rd}
  



# Misc
  
  ## Talking Duck
  - There was an audio file in the question, listening to that it sounded like morse code.
  - used a morse code decoder to find the flag
  ### Flag:
    v1t{DUCK_S0S_S0S}

  ## Emoji Thief
  - there was an emoji in the question used an emoji to text decoder online to find the flag
  ### Flag:
    v1t{fr_gng_use_AI_t0_s0lv3_ctf}

  
  ## RotBrain
  - noticed the file was reversed it was given as gnp.egami
  - tried just renaming the file but didn't work
  - then tried reversing the whole image but still didn't get the flag
  - At last tried reversing all the bits of the file too which worked and found the flag
  ### Flag:
    v1t{r3v_1mg_4ge}


  ## Blank
  - there was a file named blank.png, the image was completely white
  - the flag was hidden in the image so tried using a steganography software online
  - found the flag by browsing bit planes
  ### Flag:
    v1t{wh1t3_3y3s}


  ## Specimen 512
  - there was a .fasta file given in the challenge
  - there were hints in the file in the header found encoding=base64->triplet-codon
  - used that to decode records
  - found a zip archive, in which there was the flag
  ### Flag:
    v1t{30877432d1026706d7e805da846a32c3}


  ## Polyglot
  - The clue given that the file was only openable on Windows and the fact that we had to watch the duck indicated that it might mean that the image was also something else. The image itself was empty and had nothing, but upon opening it in vlc media player, it revealed a video.
  - After thinking to extract the frames from the video, I discovered a method to take the RIFF header of the video, and finding its offset to extract singular frames as pngs. Then i found that in one of the images, a password was given. This wasn't the flag.
  - Thinking about zip files and their requirement for a password, I had to find a PK header offset at a position in the file, and it gave back a zip file. 
  - Opening this with the password gave an image which still didn't reveal the flag, and being stumped i referred to online sources
  - Realized I had to use steghide for the jpeg inisde the zip using the password which finally output a txt file with the flag
  ### Flag:
    v1t{duck_l0v3_w4tch1ng_p2r3}

