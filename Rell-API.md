1. [Filehub](https://github.com/snieking/rell-filestorage/wiki/Rell-API#filehub)
  1.1. [Admin Operations](https://github.com/snieking/rell-filestorage/wiki/Rell-API#admin-operations)
  1.2. [Admin Queries](https://github.com/snieking/rell-filestorage/wiki/Rell-API#admin-operations)
2. [Filechain](https://github.com/snieking/rell-filestorage/wiki/Rell-API#filechain)

# Filehub

## Admin Operations

```
register_admin(descriptor_id: byte_array)
```
> Registers a user as a administrator of the `Filehub`. Only one user is allowed to be an administrator, and it cannot be changed later.

***

```
add_filechain_application(descriptor_id: byte_array, brid: byte_array, node_url: text, source_code: text)
```
> Adds an application for adding a *Filechain* to the pool of *Common* nodes.

***

```
reject_filechain_application(descriptor_id: byte_array, brid: byte_array)
```
> **[ADMIN ONLY]** Rejects an application to add a *Filechain* to the common pool by its **brid**.

***

```
disable_filechain(descriptor_id: byte_array, rid: byte_array)
```
> Disables a *Filechain*, meaning that it no longer will be able to be selected for storing new data. A *Filechain* can only be disabled if there is at least another *Filechain* available to persist data.

***

```
add_chromia_filechain(descriptor_id: byte_array, rid: byte_array)
```
> **[ADMIN ONLY]** Adds a *Filechain* to the *Chromia* node pool.

# Filechain