# Uploader API
The uploader is the important class. It managed the file `queue$` and also allow to add new hooks or filter. Also is it possible to overwrite some functions to use this instead of the hook functionality.

## Overview
* [Uploader options](https://github.com/uniprank/ng2-file-uploader/wiki/Module-API#uploader-options)
* [Hook functionality](https://github.com/uniprank/ng2-file-uploader/wiki/Module-API#hook-functionality)
* [Overwrite functionality](https://github.com/uniprank/ng2-file-uploader/wiki/Module-API#overwrite-functionality)
* [File options](https://github.com/uniprank/ng2-file-uploader/wiki/Module-API#file-options)
* [Directives](https://github.com/uniprank/ng2-file-uploader/wiki/Module-API#directives)

## Uploader options
```js
interface TransferOptions {
    // Path to server where the files be uploaded
    url?: string;
    // File alias default is `file`
    alias?: string;
    // An object with header informations
    headers?: Object;
    // A list of filters which are extend the default list
    filters?: FileFilter[];
    // A list of data to be sent along with the files
    formData?: Object[];
    // Automatically upload new files when they are adding to the queue
    autoUpload?: boolean;
    // Request methode (default POST) - HTML5 only
    method?: string;
    // Remove file from queue when upload was successfull
    removeBySuccess?: boolean;
    // Limitation of files at the queue (-1 is unlimited)
    queueLimit?: number;
    // Activate CORS - HTML5 only
    enableCors?: boolean;
    withCredentials?: boolean;
    uniqueFiles?: boolean;
}
```
### Default initialisation of uploader option
```js
TransferOptionsDefault: TransferOptions = {
    url: '',
    alias: 'file',
    headers: {},
    filters: [],
    formData: [],
    autoUpload: false,
    method: 'POST',
    removeBySuccess: false,
    queueLimit: -1,
    enableCors: false,
    withCredentials: false,
    uniqueFiles: false
};
```
## Hook functionality
The hooks can be used to manage some different interactions. Possible hooks are listed below. But not all are currently implemented.
```js
enum hookType {
    beforeAddingFile,
    afterAddingFile,
    errorAddingFile,

    // is called before a file is uploaded
    prepareUploadFile,
    // is called by upload progress
    progressUploadFile,
    // is called by success
    successUploadFile,
    // is called by success / error / abort
    completeUploadFile,
    // is called by error / abort
    failedUploadFile,
    cancelUploadFile,   // not implemented right now

    prepareUploadAll,   // not implemented right now
    progressUploadAll,  // not implemented right now
    completeUploadAll
}
```
## Overwrite functionality
To overwrite the uploader function just use the following introductions.
```js
// list of possible overwrite functions
onAddFileAll(_uploader: Transfer): void { return; }
onAddFile(_file: FileManager): void { return; }
onAddFileError(_file: FileManager): void { return; }
onBeforeUploadAll(_uploader: Transfer): void { return; }
onBeforeUpload(_file: FileManager): void { return; }
onProgress(_uploader: Transfer, _progress: any): void { return; }
onProgressFile(_file: FileManager, _progress: number): void { return; }
onProgressFileSpeed(_file: FileManager, _progress: any): void { return; }
onSuccess(_file: FileManager, _response: any, _status: number, _headers: any): void { return; }
onError(_file: FileManager, _response: any, _status: number, _headers: any): void { return; }
onComplete(_file: FileManager, _response: any, _status: number, _headers: any): void { return; }
onCompleteAll(_uploader: Transfer): void { return; };

this.uploader.onAddFile = (_file: FileManager): void => {
    // internal code
}
```
# FileManager API

For the FileManager you can also put your own options to the directive. It's used to overwrite the based upload options from the `uploader` class. For more information read text below.

## File options
With some hooks is it possible to overwrite some uploader options. If the file options are not overwritten the uploader used the normal uploader options to upload the file. Not all uploader options are used for the file options.
```js
interface FileManagerOptions {
    // for all settings (default: use url from TransferOptions) if empty
    // Path to server where the file be uploaded
    url?: string;
    // File alias default is `file`
    alias?: string;
    // An object with header informations
    headers?: Object;
    // A list of data to be sent along with the files
    formData?: Object[];
    // Request methode (default POST) - HTML5 only
    method?: string;
    // Remove file from queue when upload was successfull
    removeBySuccess?: boolean;
    // Activate CORS - HTML5 only
    enableCors?: boolean;
    // With credentials
    withCredentials?: any;
}
```

## Directives
* **ng2File2Select**
```html
<input type="file" ng2File2Select 
        [uploader]="uploader"
        [fileOptions]="fileOptions"
        (fileHoverStart)="onFileHoverStart($event)"
        (fileHoverEnd)="onFileHoverEnd($event)"
        (fileAccepted)="onFileAccepted($event)" 
        (fileRejected)="onFileRejected($event)" />
<input type="file" ng2File2Select multiple 
        [uploader]="uploader"
        [fileOptions]="fileOptions"
        (fileHoverStart)="onFileHoverStart($event)"
        (fileHoverEnd)="onFileHoverEnd($event)"
        (fileAccepted)="onFileAccepted($event)" 
        (fileRejected)="onFileRejected($event)" />
```
The attribute **uploader** `<Transfer>` must be an instance of ng2File2Select.<br/>
The attribute **fileOptions** `<FileManagerOptions>` is an instance of ng2File2Select.<br/><br/>
The EventEmitter **fileHoverStart** `<any>` is an instance of ng2File2Select.<br/>
The EventEmitter **fileHoverEnd** `<any>` is an instance of ng2File2Select.<br/>
The EventEmitter **fileAccepted** `<FileManager[]>` is an instance of ng2File2Select.<br/>
The EventEmitter **fileRejected** `<Error>` is an instance of ng2File2Select.
* **ng2File2Drop**
```html
<div ng2File2Drop
    [uploader]="uploader"
    [fileOptions]="fileOptions"
    (fileHoverStart)="onFileHoverStart($event)"
    (fileHoverEnd)="onFileHoverEnd($event)"
    (fileAccepted)="onFileAccepted($event)"
    (fileRejected)="onFileRejected($event)"></div>
```
The attribute **uploader** `<Transfer>` must be an instance of ng2File2Drop.<br/>
The attribute **fileOptions** `<FileManagerOptions>` is an instance of ng2File2Drop.<br/><br/>
The EventEmitter **fileHoverStart** `<any>` is an instance of ng2File2Drop.<br/>
The EventEmitter **fileHoverEnd** `<any>` is an instance of ng2File2Drop.<br/>
The EventEmitter **fileAccepted** `<FileManager[]>` is an instance of ng2File2Drop.<br/>
The EventEmitter **fileRejected** `<Error>` is an instance of ng2File2Drop.
* **imgPreview**
```html
<img src="" imgPreview [image]="file" />
```
The attribute **image** `<FileManager>` must be a instance of imgPreview.
* **progressBar**
```html
<progress progressBar [progress]="(file?.progress$ | async)" max="100"></progress>
```
The attribute **progress** `<{total, loaded, percent, speed, speedToText}>` must be a instance of progressBar.