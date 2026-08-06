# Attn this is a draft and is not finished!!!
# MediaWiki setup using Ansible.
The first thing I always do before starting any project that needs sudo commands is setting myself to root/superuser by running ```sudo su```. That tells the terminal to set us to a superuser(a user with all permissions).
Next we have to run ```apt update``` to make sure we have the current version; if you get a output of ```apt- invalid command``` try to run ```apt install``` to install apt if it isn't already.
After apt is updated we need to run ```apt install software-properties-common``` which allows us to manage independent software vendor software sources like PPA(you see soon!), the output should look somewhat like this<img width="1030" height="210" alt="image" src="https://github.com/user-attachments/assets/282715f8-a19a-4b4b-a616-cdaabd22d686" />
Next run ```add-apt-repository --yes --update ppa:ansible/ansible``` which is why we installed the manager so we can get the reposiory for PPA and Ansible, the output should look something like this.<img width="1095" height="801" alt="image" src="https://github.com/user-attachments/assets/eb2057a0-04e1-4d2a-a630-e104d11d930d" />
Now that we have all the requirements done we can install Ansible by running ```apt install ansible```which will put out a ton of code and then ask y/n like shown <img width="1095" height="581" alt="image" src="https://github.com/user-attachments/assets/b8f8d9f5-0dc8-4e39-b2fb-be92354752c1" />
Input ```y``` and hit enter. Once you input that it will continue to install and a progress bar will show up, wait until it goes back to the user command input that ends with $ <img width="1096" height="197" alt="image" src="https://github.com/user-attachments/assets/4eb88b30-89db-4ae8-8631-15cb0c2b86c6" />


