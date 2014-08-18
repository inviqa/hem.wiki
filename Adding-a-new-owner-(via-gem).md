In order to add a new owner via rubygems.org you must first have the following:

- ruby + rubygems installed
- An account marked as an owner on rubygems.org
- The email of the rubygems.org account you wish to add as an owner

Once you have the following, you can add a new owner as follows:

```
gem owner hobo-inviqa -a <email-of-new-owner>
```

If you have not previously logged in to rubygems via the CLI it will prompt you for your rubygems user / pass.